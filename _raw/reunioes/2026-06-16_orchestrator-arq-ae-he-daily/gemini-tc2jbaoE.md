# ð Observações  

 jun. 16, 2026

## \[Orchestrator/Arq. AE/HE\] Daily

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com)

Anexos [\[Orchestrator/Arq. AE/HE\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA2MTZUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?usp=drive_web&tab=t.gv0m98onscmn) 

  
  

### Resumo

Reunião abordou melhorias técnicas, atualizações de infraestrutura e alinhamento estratégico sobre fluxos de Loan Application.  
  
**Desenvolvimentos de funcionalidades técnicas**  
Implementação de novas estruturas para intenção de renda e aprimoramento de logs no Backend for Frontend para monitorar redirecionamentos. Finalização de componentes iframe aguarda clarificação técnica externa.  
  
**Integração e fluxos operacionais**  
Revisão do fluxo de Loan Application para gestão independente de tarefas de análise sem intervenção da unidade de negócios. Bloqueios em ofertas por política de isenção serão mitigados via submissão de arquivos.  
  
**Desafios de dados e comunicação**  
Identificada falta de atributos essenciais em eventos de Customer IO, dificultando a criação de regras de comunicação eficazes. Decisão de mapear dados como atributos de contato foi estabelecida como solução temporária.

  
  

### Próximas etapas

  - \[Tatiana Nogueira\] Criar Atributo Operacao: Solicitar a criacao do atributo de tipo de operacao para o time de estruturacao.
  - \[Gustavo Bertolino\] Agendar Visao Tecnica: Agendar um horario para apresentar a visao tecnica da tela de decisao assistida aos membros interessados.
  - \[O grupo\] Debater Notas: Participar da reuniao agendada para discutir e decidir os detalhes sobre o recurso de notas.
  - \[Thiago Kido\] Ajustar Laudo: Implementar as alteracoes necessarias na parte de inspecao do backoffice apos concluir a tela de frame.

  
  

### Detalhes

  - **Spike de Intenção de Renda e Residência**: Vinicius Rodrigues está trabalhando em uma \*spike\* para estruturar a intenção de renda e residência, seguindo um modelo similar ao de documentoscopia. A intenção gerará um documento, e o objetivo é configurar o número de retentativas diretamente pelo time para obter maior controle sobre o processo ([00:00:01](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.fjwz8ix5zsbz)).
  - **Atualizações da Hub e Melhorias em Logs**: Mateus Alcova adicionou eventos de análise de visualização de página e cliques no botão principal do \*banner\* e na seta na Hub. Durante esse processo, foi identificado um problema de redirecionamento infinito na criação de \*leads\*, o que resultou na implementação de novos registros de \*logs\* no \*Backend for Frontend\* (BFF) e no \*DataDog\* para monitorar clientes que permanecem na tela por mais de um minuto ([00:01:33](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.4mii7g7oe84c)).
  - **Estruturação de Recursos na Loan Application**: Renato Filippelli está conduzindo uma \*spike\* para estruturar o recurso de razões na \*Loan Application\*, mas ainda não avançou para uma estrutura final devido a discussões de nível de produto que estão em andamento ([00:02:49](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.na0tb68kpt6e)).
  - **Fluxo de Integração e Telas de Decisão**: Gustavo Bertolino desenhou um fluxo em que a \*Loan Application\* gerencia a criação e atualização da tarefa de análise, sem necessidade de envolvimento da unidade de negócios. Foi sugerida uma reunião dedicada para discutir detalhes técnicos da tela de decisão assistida e definir pendências sobre botões e a funcionalidade de notas, assegurando que todo o time esteja alinhado ([00:02:49](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.na0tb68kpt6e)).
  - **Alinhamento sobre a Funcionalidade de Notas**: O time discutiu a funcionalidade de notas, que pertence à \*Loan Application\*. Uma reunião foi agendada para o dia seguinte, com a inclusão de Lucas para trazer a visão sobre a questão do beneficiário (\*pencíario\*), visando decidir os próximos passos sobre essa funcionalidade ([00:04:24](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.rxa28249egmr)).
  - **Atualizações do Componente Iframe e Vistoria**: Thiago Kido está finalizando o componente \*iframe\*, após ter implementado um \*fallback\* temporário em \*stage\* devido a alterações na autenticação da Autovist. Após concluir essa parte, o foco mudará para alterações necessárias na tela de inspeção no \*backoffice\*. Existe uma pendência quanto à resposta da Autovist sobre o \*link\* do \*iframe\*, que ainda precisa de esclarecimento técnico ([00:06:29](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.badbtdcdz0vk)).
  - **Integração de Workflow e Política de Isenção**: Vinicius Rodrigues finalizou os ajustes no \*workflow\*, que agora conta com uma \*feature flag\* aguardando ativação. O processo de oferta está atualmente bloqueado pela política de isenção de vistoria, mas a expectativa é que a adoção do \*fallback\* para submissão de arquivos comprobatórios resolva essa questão ([00:08:45](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.hb4o6qf5s6z7)).
  - **Desafios com Dados no Customer IO**: Ronaldo Dias expôs dificuldades com a falta de dados, como o tipo de operação (\*top\*) e o valor total, nos eventos enviados ao \*Customer IO\*, o que impede a criação de regras de comunicação eficazes. A equipe discutiu a necessidade de mapear esses dados como atributos do contato ou incluí-los nos eventos de etapa, visto que os eventos atuais de \*Loan Application Updated\* não contêm essas informações preenchidas ([00:09:58](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.8cl75u7rqxg7)).
  - **Arquitetura de Eventos e Identificação de Contato**: O time debateu a estrutura de eventos e como o \*Customer IO\* gerencia os usuários. Foi esclarecido que cada \*Loan Application\* cria uma nova entidade de contato, o que gera complexidade para manter informações históricas do cliente. O \*Customer IO\* está sendo utilizado como uma solução paliativa enquanto a equipe avalia alternativas mais eficazes para lidar com essas comunicações e atributos ([00:12:55](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.dfgzbszh2w7x)).
  - **Encerramento e Próximos Passos**: A reunião foi encerrada com o compromisso de Gustavo Bertolino agendar uma sessão à parte para discutir a visão técnica da tela de decisão assistida e a funcionalidade de notas com Lucas e Tatiana Nogueira, garantindo que o alinhamento necessário ocorra antes da implementação ([00:23:28](https://docs.google.com/document/d/1_xxT01htgfUv2YNHkj1XYADhrLW3OIfmc7ytc2jbaoE/edit?ouid=108913238464406425154#heading=h.h89vos6r4b5l)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=addGE3qZ1cAmIlBUuQL5DxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 16, 2026

## \[Orchestrator/Arq. AE/HE\] Daily - Transcrição

### 00:00:01

  

**Tatiana Nogueira:** Quem puxa o board aí?

**Vinicius Rodrigues:** Posso puxar aqui? Boa. Vou começar por mim. Eh, tô trabalhando nessa spike aqui paraa gente eh estruturar como vai ficar a intenção de a intenção para renda e residência, assim como a gente tem para documentoscopia. Inclusive, é a mesma coisa, tá? Eh, essa intenção de renda e residência, ela vai gerar um dói, porque no fim acabou que dói é um documento, né? Independente do para que ele serve. Então essa spike aqui é só para complementar as tarefas que já foram criadas para também acomodar a intenção, tá? Antes a intenção ela acontecia dentro do do componente, por baixo dos planos, mas a gente prefere fazer a intenção porque assim, a gente configura o número de retentativas. Eh, então isso fica do nosso lado. Beleza? Tá, Marcelinho? Tá de fog, tá tá off hoje pela manhã, né, Mari? Também, então vamos passar pelo pro

**Renan Santos:** Так.

**Mateus Alcova:** Boa.

**Vinicius Rodrigues:** Mat.

**Mateus Alcova:** Aqui o que tá em code review é da hub. Eh, eu tô em conversa com a Mari, eu subi em stage ontem e a gente tá começando a testar, ver se tá tudo certo.

  
  

### 00:01:33

  

**Mateus Alcova:** E aí na hub, pessoal, eu já adicionei os eventos de analytics de page viiew e também o ô Tati, eu coloquei cliques no evento de clique no botão principal ali do banner e na setinha também, tá bom? Pra gente mensurar daí. Beleza? Aí eu passo o os nomes específicos que eu coloquei ali. Eh, só tô aguardando pra gente fechar isso logo já. Eh, testar mesmo e e boa. E aí a a tesca em que eu puxei ali até tá em code review agora, é mais uma questão ontem que eu vi, né? Eu fui executar um edit ontem para criar um lead e ele ficou na tela redirecionamento infinito assim, tipo, não respondia. Eu falei: "Pô, aqui tem uma oportunidade pra gente melhorar referente a logs e tal". E eu já acabei de colocar um log ali no BFF e também na dashboard de no data doog. Eh, eu coloquei lá um filtro, né? a a eh clientes que estão aguardando acima de 1 minuto nessa tela, tá? E tem alguns casos já, tá, pessoal? Tem caso de até de meia hora aqui.

  
  

### 00:02:49

  

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** Boa. Vou analisar mesmo, Renato.

**Renato Filippelli:** Boa. Eh, tô com a spike de estruturar o o recurso ali de razões, né, da L application. A gente tá em algumas discussões, eh, a nível de um pouco mais de de produto, eu não consegui avançar numa estrutura final ainda.

**Vinicius Rodrigues:** Boa. Fechou. Acho que aqui do board. É isso. Vou passar pro Deus, tá?

**Gustavo Bertolino:** Boa.

**Vinicius Rodrigues:** Go\!

**Gustavo Bertolino:** Ess code review é o fluxo que eu tinha desenhado lá e eh não conseguimos falar ontem, mas é basicamente para eh confirmar ali com quais vão ser as integrações ali. ajustei de acordo com a visão que vocês trouxeram ontem do tipo, a LAAP já vai se encarregar de uma vez que tem o step ali, ela vai criar o a tarefa de análise e uma vez que atualizado a análises, ele também repercute ali no step, não tendo o envolvimento da BU, portanto, mas eu acho que seria legal mostrar para no pós dele, por exemplo, para ver os detalhes ali da tela de decisão assistida, porque tem alguns outros pontos ali. E a gente precisa ter um entendimento ali, todo mundo fica na mesma página.

  
  

### 00:04:24

  

**Gustavo Bertolino:** Aí vocês assim, se vocês preferirem, posso mostrar no pós dele agora ou senão eu marco um horário à parte pra gente discutir sobre a de tela ali, botões já consegui desenvolver, mas aí tem os bloques ali porque tem muitas indecisões ainda, né, de vai ter o botão ou não penciar e a questão de notas lá também, enfim, tem coisas ainda a serem definidas. Então eu tem tô com código aqui, mas eu eu entendo que a gente precisa decidir isso primeiro.

**Vinicius Rodrigues:** Boa.

**Gustavo Bertolino:** a gente discutir também, tá, num horário à

**Ronaldo Dias:** O o notas, o Renan já puxou Macau para amanhã cedo,

**Gustavo Bertolino:** parte.

**Vinicius Rodrigues:** Beleza.

**Ronaldo Dias:** né? Eh, acho que a Tátia aceitou. A Tátia, acho que é você e a Érica é bem importante estar lá também, tá? Depois eu vou a gente reforçar com a Érica também paraa gente debater o martelo logo em relação a

**Gustavo Bertolino:** É, e o Lucas também acho que é interessante ele trazer a visão dele,

**Ronaldo Dias:** isso.

**Gustavo Bertolino:** né? Porque ele que tinha trazido essa questão de ter o penciário ali e tudo mais.

**Ronaldo Dias:** Boa.

**Gustavo Bertolino:** Acho que interessante ele passar para Tats também essa questão.

  
  

### 00:05:31

  

**Ronaldo Dias:** Deixa eu até botar aqui que acho que ele nem tá no

**Gustavo Bertolino:** Eh, acho que até mais que a Érica,

**Ronaldo Dias:** invit

**Gustavo Bertolino:** porque a Érica ela tá mais envolvida ali com o design dos botões e tal, entendeu?

**Tatiana Nogueira:** O que que tá pegando?

**Ronaldo Dias:** a do notas pra gente bater o martelo.

**Tatiana Nogueira:** Ah,

**Ronaldo Dias:** Então,

**Tatiana Nogueira:** verdade.

**Ronaldo Dias:** acabei de colocar o Lucas

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** aqui.

**Vinicius Rodrigues:** para fechar aqui

**Tatiana Nogueira:** Ô, só uma dúvida, eh, a gente precisa envolver esse jeitus porque acho que o notas é um meio que genérico, né?

**Vinicius Rodrigues:** do

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** Ou?

**Renan Santos:** Não, não necessário.

**Aurelio Saraiva:** notas pertence a long application,

**Renan Santos:** Para,

**Ronaldo Dias:** não

**Aurelio Saraiva:** tá?

**Renan Santos:** é para para dúvida acho que não precisa,

**Tatiana Nogueira:** Ah,

**Aurelio Saraiva:** Cim.

**Tatiana Nogueira:** tá bom. Beleza.

**Renan Santos:** né?

**Thiago Kido:** Bom, esse die Frame eu tô quase fechando ele já.

**Ronaldo Dias:** Eh

**Thiago Kido:** Só tô fazendo alguns ajustes ali eh, antes de abrir o PR. Ontem eu tive alguns probleminhas por conta daquele daquela questão lá da da da autenticação que eu comentei que a autovist mudou e tudo mais.

  
  

### 00:06:29

  

**Thiago Kido:** Eu acabei tendo que subir um fallback temporário ali em stage para conseguir criar e consultar as as vistorias na Autovist, mas já tô terminando ele. Eh, um ponto que eu esqueci de comentar ontem que eu dei o contexto para vocês, mas eu não falei que que faltava pra gente fechar essa questão da vistoria, né? Então, além dessa dessa tela de iframe que fecha o componente, tem o essa de decisões assistidas que o que o Gustavo tá tocando, mas também pro pro pra visualização lá no backoffice também tem uma parte do lado que a gente vai ter que fazer algumas alterações lá em Spection. Então, assim que eu fechar essa parte de do frame, eu começo a olhar para essa para essa para essa parte do laudo, beleza?

**Vinicius Rodrigues:** mais algum ponto

**Renan Santos:** Uma dúvida de de componente aqui do essas duas tarefas aí já fecham o que é componente?

**Thiago Kido:** Na verdade é uma só, é que a uma é a uma subtarefa,

**Renan Santos:** Ah, boa, boa.

**Thiago Kido:** é só do frame. Essa daí a gente meio que já fecha o componente. A única coisa que acaba ficando pendente é a questão do link, que a autovist ainda não respondeu pra gente. Eles liberaram a questão do iframe, mas aquele a URL meio que muda.

  
  

### 00:07:50

  

**Thiago Kido:** Então eles não falaram pra gente se eles vão começar a devolver isso no na response que a gente faz a chamada para eles, se a gente vai ter que de repente adaptar do nosso lado. Também não falaram como é que vai ficar em produção também. Então isso meio que tá pendente ainda do

**Gustavo Bertolino:** Quido, é o link do laudo ou o link do do wifame?

**Renan Santos:** Tá

**Thiago Kido:** do

**Gustavo Bertolino:** Ah,

**Renan Santos:** boa.

**Gustavo Bertolino:** tá.

**Thiago Kido:** iframe

**Renan Santos:** Aí uma uma dúvida técnica só rapidão rapidão, só eh o front que bate direto inspection ali para pegar essa informação ou vocês t a gente foi foi feito alguma camada antes de Iso.

**Thiago Kido:** tem aí bate no BFF aí.

**Renan Santos:** Desculpa da FF vai direto

**Gustavo Bertolino:** O vai paraa inspection.

**Renan Santos:** para

**Thiago Kido:** Isso,

**Gustavo Bertolino:** Inspection tem eh se integra com o fornecedor. Não é isso,

**Thiago Kido:** isso.

**Renan Santos:** isso.

**Gustavo Bertolino:** Kid?

**Renan Santos:** Boa.

**Thiago Kido:** Да.

**Vinicius Rodrigues:** Boa. Aproveitando o assunto de vistoria, eh, acho que com a última tese que eu subi,

**Renan Santos:** Beleza.

**Vinicius Rodrigues:** que foi o a o o ajuste lá no workflow, eh, a gente fechou do nosso lado, tá?

  
  

### 00:08:45

  

**Vinicius Rodrigues:** Então tem uma tesque, tem uma tesque ali que é só para ativar essa funcionalidade no nosso workflow, né? Porque ficou como fit refleg, então quando ela for ativa já vai tá tudo integrado, tá? Se o usuário for rejeitado na inserção de vistoria, ele tga a tesque de coleta de a a tesque de coleta e na sequência, quando ela é completa, ele ele cria a tesque de backupse. Então a tela já tá sendo renderizada, né? Porque o pessoal ali já tem um preview da tela do componente. E agora, eh, para ligar é só é só ativar, tá? A tiver essa tesc.

**Ronaldo Dias:** Vine, uma dúvida. A política de isenção de vistoria,

**Vinicius Rodrigues:** Oi.

**Ronaldo Dias:** ela tá blocante pra gente ver a oferta ainda?

**Vinicius Rodrigues:** Tá blocante ela. É,

**Ronaldo Dias:** Tá.

**Vinicius Rodrigues:** tá blocante porque ainda faz sentido, né? Porque a gente eh só só não faz sentido ser blocante a partir do momento em que a gente eh adotar esse esse fallback aí do usuário submeter os arquivos comprobatórios,

**Ronaldo Dias:** Tá,

**Vinicius Rodrigues:** né?

**Ronaldo Dias:** acho que esse era um um que eu tô botando uma uma uma umas boas fichas aqui de que vai mudar bastante o jogo, por isso que eu questionei um pouco mais aí,

  
  

### 00:09:58

  

**Vinicius Rodrigues:** Sim, sim,

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** com certeza. M.

**Ronaldo Dias:** Boa. Deixa eu só responder aqui rapidinho, Tati, eh, sua dúvida do Customer IO. Eh, e acho que até para esclarecer para todo mundo. No evento Low Application Updated, a gente tem o Condition Net Values e Condition Total Valuies. Eh, eu não sei por uma pessoa que em teoria recebeu a comunicação ali, eh, o evento de updated dela, o último evento que veio de updated dela, eh, ainda tava com essa informação vazia. Então eu não sei se que pode ter rolado. Em teoria ele chegou no proposal choice, só que esse valor ainda tava vazio aqui, tá? No evento, mas mesmo se ele tivesse preenchido, eu acho que não funcionaria, tá? Porque o customer IO, ele tá olhando pro step, ele consegue olhar pro evento de step e pro evento de atributos. Eh, como esse é um evento diferente, eu não tenho visibilidade dele na hora de configurar a campanha. Então, ou teria que tá setado com um atributo no contato ou teria que tá no evento de de step o valor, tá?

**Tatiana Nogueira:** Bom,

**Ronaldo Dias:** Acho que foi esse até o ponto principal que a gente esbarrou.

**Tatiana Nogueira:** então começa sem o valor.

  
  

### 00:11:21

  

**Tatiana Nogueira:** Começa sem o valor, mas pensando em ter a regra de comunicação na braz,

**Ronaldo Dias:** É,

**Tatiana Nogueira:** daí acho que é um ponto importante pra gente avaliar como que a gente consegue ter o dado do valor para as comunicações

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** ficarem melhores.

**Ronaldo Dias:** Isso vale para pra nossa de first lowan também, tá? Também tá sem valor.

**Tatiana Nogueira:** Isso. Tá bom. Beleza.

**Ronaldo Dias:** Tá

**Tatiana Nogueira:** Então só preciso criar pedir para criar o atributo de top,

**Ronaldo Dias:** isso?

**Tatiana Nogueira:** né?

**Ronaldo Dias:** Porque acho que esse deixa eu só garantir que não tá mapeado, mas eu acho que não tá não. Tá não.

**Renan Santos:** Você comentou evento

**Tatiana Nogueira:** Mateus

**Ronaldo Dias:** A gente tá mandando, é, a gente tá mandando conditions,

**Tatiana Nogueira:** já.

**Ronaldo Dias:** created,

**Renan Santos:** dia?

**Ronaldo Dias:** low application version. Ah, tem o max appr approve de total value que também tá vazio, tá? Não, não, não foi esse que resolveu.

**Tatiana Nogueira:** Uhum.

**Ronaldo Dias:** Person ID, a version da person, product e updated. É isso que a gente tá mandando no evento de low application updated,

**Tatiana Nogueira:** Tá,

**Ronaldo Dias:** tá?

**Tatiana Nogueira:** eu vou pedir para criar o atributo.

**Ronaldo Dias:** Isso.

  
  

### 00:12:12

  

**Tatiana Nogueira:** Tá bom. Muito obrigada.

**Renato Filippelli:** Mas desculpa, criar o atributo do quê?

**Ronaldo Dias:** Mas

**Tatiana Nogueira:** De top,

**Renato Filippelli:** O atributo de operation type.

**Ronaldo Dias:** mas

**Renato Filippelli:** É isso?

**Tatiana Nogueira:** não sei o nome.

**Renan Santos:** É o que der para identificar que

**Renato Filippelli:** É, é, acho que a gente precisa alinhar certinho o que que tem que criar de um lado pro outro

**Tatiana Nogueira:** Ah, tá bom.

**Ronaldo Dias:** é,

**Tatiana Nogueira:** Não,

**Renato Filippelli:** aí.

**Tatiana Nogueira:** mas quem vai criar é o time de estruturação.

**Renan Santos:** Não é, não é criar, não é criar na lap,

**Ronaldo Dias:** mas é emitir evento.

**Tatiana Nogueira:** Estruturação.

**Renan Santos:** Renato. Não é criar um

**Renato Filippelli:** Não, eu entendi. Mas

**Ronaldo Dias:** Eh,

**Tatiana Nogueira:** Eu peço para te procurar, Renato.

**Renan Santos:** não.

**Tatiana Nogueira:** Pode ser que daí faz esse alinhamento.

**Ronaldo Dias:** tá.

**Renato Filippelli:** é

**Ronaldo Dias:** sugestão para funcionar melhor na no customer eu,

**Tatiana Nogueira:** Так.

**Ronaldo Dias:** tá? Talvez seja melhor criar no contato, porque senão a gente tem que ficar propagando essa informação em todos os eventos.

**Renan Santos:** É isso que eu perguntar. Você falou que tem um evento de tipo su identificação que só manda atributos no cluster.

  
  

### 00:12:55

  

**Ronaldo Dias:** Pera aí, ó. Deixa eu mostrar para vocês. Eh, tela inteira. Ah,

**Tatiana Nogueira:** M.

**Ronaldo Dias:** ele ainda não aprendi como é que eu configura a tela inteira aqui. Pera aí. Janela. também não deixa. Então, pera aí. Acho que é esse, ó. Eh, que que acontece? A gente tem dois eventos que a LAP tá emitindo pro customer IO. Um é Woodstep, tá? que ele tem esses dados aqui, puxar vocês mais pro canto. Então, ele basicamente tem data de criação,

**Renan Santos:** Вот

**Ronaldo Dias:** a lap, a person, o produto, o step name e o status, tá? E é isso que tá sendo filtrado lá na campanha para fazer o disparo. A campanha tá sendo feita em cima do step, tá? Então a de crédito aprovado, né, de para engajar o cliente da de propostas, ele vê o producte autoecut com status pending com step name proposal choice, tá? E aí ele vê como critério de saída, se eu não me engano, o step completed, tá? Se eu não me engano, acho que é isso que tá configurado lá. Eh, existe um outro evento que a gente também tá mandando pro pro customer, que é o low application updated, que é toda vez que a LAP atualizada.

  
  

### 00:14:19

  

**Ronaldo Dias:** Aí o que eu falei que o último caso, né, aqui em cima ele ordena do mais recente pro mais antigo, né? Então o evento mais recente que eu tenho de low application updated foi esse aqui para esse cliente, tá? E ele recebeu lá o a comunicação do proposal choice, tá? Eh, e aí eu tenho esses dados aqui dentro, tá? O problema é que na interface do customer IO,

**Renato Filippelli:** Mhm.

**Ronaldo Dias:** na hora de configurar a campanha, eu configuro a campanha baseada em um evento e aí eu tenho acesso ao atributo desses desse evento específico e eu consigo pegar os dados do contato, tá? Eu vou trocar de guia que aí fica mais fácil, fica mais tangível aqui de mostrar. Pera aí.

**Renan Santos:** Mas esse dado do contato que você tá falando, tipo, é um outro L point lá que eu tenho que bater no customer para atualizar o contato.

**Ronaldo Dias:** É, pode ser na atualização, pode ser na criação do contato,

**Aurelio Saraiva:** Mas o contato, Ronaldo,

**Ronaldo Dias:** tá?

**Aurelio Saraiva:** ele é atualizado com os dados inverso, né? Ele vai direto para contact, né? e não para para um evento, ele vai para um evento especificamente contact

**Ronaldo Dias:** Isso.

**Aurelio Saraiva:** updates.

**Ronaldo Dias:** Só que o o Hermes atualiza aqui.

  
  

### 00:15:28

  

**Ronaldo Dias:** Então, se a gente atualiza lá, atualiza aqui, tá?

**Aurelio Saraiva:** Isso não, isso a gente atualiza no ali e e na em person, né, ele vai replicar para lication essa informação e em seguida vai replicar para c\*, né?

**Ronaldo Dias:** Ó, é porque aqui vocês estão vendo uma outra guia agora, né? Tá, tá workflow. Eh, que que acontece aqui? A gente tá filtrando pelo evento step created, certo?

**Renato Filippelli:** Угуm.

**Aurelio Saraiva:** Certo.

**Ronaldo Dias:** Não sei se tá pequenininho para vocês. Então aí lá tem tem os filtros aqui que foi o que eu comentei,

**Aurelio Saraiva:** Так.

**Ronaldo Dias:** né? Aqui ele tem a parte que ele faz o disparo. Quando eu vou configurar o disparo, quais variáveis que eu tenho acesso aqui na interface do customer? Eh, eu tenho as informações do evento que eu tô sendo trigado, que nesse caso é o step created, tá? E aí ele me mostra até o preview. Então eu tenho acesso às variáveis, estão no step created, tá?

**Renato Filippelli:** Угу.

**Ronaldo Dias:** E eu tenho acesso aos atributos desse contato, por isso que eu falei no contato, porque senão a gente teria que mandar todo o evento que viesse stepate, ia ter que falar se é top ou não, sabe?

  
  

### 00:16:37

  

**Ronaldo Dias:** Ou até em algum updated também. Eh, aqui se a gente coloca aqui, fira uma informação que é geral do cadastro da pessoa, tá? Eh, o nosso já tem data de nascimento, tem o primeiro nome, já tem umas informações aqui que são comuns em todas as mensagens e que não tende a ter mudança. Então, eh, a pessoa não vai muito provavelmente mudar de nome. É, é mais estático esse tipo de coisa, nem de data de nascimento, tá? Aí o produto e tudo mais. Então isso aqui é quando a gente cria o contato eh da pessoa no Hermes, ele propaga para cá essa informação com essas variáveis,

**Renato Filippelli:** Ja.

**Ronaldo Dias:** tá? Se a gente pegar os produtos da esteira antiga, eles têm mais variáveis até, tá?

**Aurelio Saraiva:** Tá.

**Ronaldo Dias:** Eh,

**Aurelio Saraiva:** E você tá querendo usar que valor

**Ronaldo Dias:** aqui fala setop,

**Aurelio Saraiva:** aí?

**Ronaldo Dias:** porque aqui a gente passa uma única vez e eu consigo enxergar em qualquer campanha, tá?

**Aurelio Saraiva:** Tá,

**Ronaldo Dias:** Esse é o ponto.

**Aurelio Saraiva:** entendi. Você quer passar pap? Talvez o valor da proposta. O valor da proposta não, né?

**Ronaldo Dias:** Proposta não, proposta não dá para ser aqui que é muda,

  
  

### 00:17:38

  

**Aurelio Saraiva:** Uhum.

**Ronaldo Dias:** né? Agora o top é é sempre top, né? Não vai deixar de ser top,

**Aurelio Saraiva:** Mas

**Ronaldo Dias:** provavelmente.

**Renato Filippelli:** Ele vai mudar. Ah, pode mudar sim.

**Ronaldo Dias:** É só se mudar a garantia, né? Tem essa.

**Renato Filippelli:** О.

**Aurelio Saraiva:** é, mas assim,

**Ronaldo Dias:** É,

**Aurelio Saraiva:** mas a probabilidade de mudar é é baixíssima nesse caso,

**Ronaldo Dias:** é, é baixa, né?

**Aurelio Saraiva:** né? Mas eh assim,

**Ronaldo Dias:** É.

**Aurelio Saraiva:** eh é que nesse ponto o que acontece, tá? A gente manda o evento de longication updated com várias propriedades e manda o evento, não o evento a gente chama point de contact update, tá? Lá do Hermes. O contact update do Hermes é o que vai o e-mail, o nome, telefone, eh eh data de nascimento, né? Todas essas informações sobre a a pessoa, tá? Eh, pra gente receber informação Topap ou outras informações que são da da LAP, tá? A gente deveria então replicar essa informação pro contact up, tá? Eh, ou seja, eu ten que replicar lá, né?

  
  

### 00:18:39

  

**Aurelio Saraiva:** Então, lá dentro da L application, a gente basicamente é só remapear os campos que a gente precisa adicionais, tá? Não precisa, não precisa nem alteração, nem um esquema, nada do gênero, tá? Apenas falar, ó, adicionando quantos campos a gente quiser lá, tá? Eh, então assim, deveria ser uma eh um ajuste simples aí, tá? Eh, ele não foi feito porque o o segment funciona diferente, tá? Então, o objetivo foi feito pro Smit e depois que entrou Cor que eh como o

**Ronaldo Dias:** bagunçou aqui, né? E e nem e era para ser temporário,

**Aurelio Saraiva:** negócio

**Ronaldo Dias:** não era pra gente ir pelo segment, né? O pelo pelo customer, desculpa,

**Aurelio Saraiva:** é se porque o o segment,

**Ronaldo Dias:** era para ser pela brazy, né? A gente acabou

**Aurelio Saraiva:** né, ele ia pegar o a informação do usuário a cada low application,

**Ronaldo Dias:** contornando.

**Aurelio Saraiva:** né, ele ia atualizando automaticamente os dados do usuário para pra proposta. Então eu nunca preciso acessar o evento L application, né? Eu acesso acesso a propriedade dentro de uma instância global, né?

  
  

### 00:19:34

  

**Aurelio Saraiva:** E aí a única coisa que seria pontual seria pros eventos de step, mas aí no Cor a gente funciona diferente, né? Então tem que mandar isso

**Ronaldo Dias:** Ó, eu peguei até o de auto equity testeira antiga,

**Aurelio Saraiva:** lá.

**Ronaldo Dias:** eles mandam low amount aqui, mas aqui eu aqui eu acho que esse é uma informação que muda muito, eu não seguiria esse mesmo formato, tá? Mas tem mais informações aqui, ó. Eh, é parecido com o de home até. Então,

**Aurelio Saraiva:** Угуm.

**Ronaldo Dias:** fala se pode mandar SMS. Acho que isso aqui foi verdade em algum momento. A gente hoje acho que nem liga tanto para isso. EGível Fidic, não sei o que representa. Sede afiliados, os nomes, né? Primeiro, último nome, se foi PQ, né? foi aprovado na PQ low amount se é um usuário

**Renan Santos:** Vel,

**Ronaldo Dias:** pass que que ser relevante e até o secepay, né?

**Aurelio Saraiva:** É só isso é importante.

**Ronaldo Dias:** Isso aqui geralmente o pessoal usa o sece para suprimir comunicação, porque tem parceiro que a gente não pode mandar mensagem, geralmente a gente acaba olhando acho que para isso, eu acredito, né?

**Renato Filippelli:** Uma dúvida, se o cliente entrar de novo na jornada, a nova proposta é sobreescrito as informações ou é um ID novo no custom?

  
  

### 00:20:37

  

**Renan Santos:** Так.

**Renato Filippelli:** É um uma nova entidade?

**Ronaldo Dias:** Excelente pergunta. Não tenho ideia. Eu acho que ele gera um novo, tá? Não tenho

**Renato Filippelli:** Porque assim, um primeiro fortil funciona,

**Ronaldo Dias:** certeza.

**Renato Filippelli:** mas dependendo de como funciona essa arquitetura, a gente precisa diferenciar, né, a

**Ronaldo Dias:** É, pera aí. Vamos ver então se eu se eu me encontro

**Renato Filippelli:** proposta.

**Ronaldo Dias:** aqui.

**Mateus Alcova:** Será que era na aba atividades do próprio usuário que você tava ali, Rolando?

**Ronaldo Dias:** Eu acho que ele cria usuários novos. Pera aí. Eh, eu vou filtrar por pelo meu e-mail e aí a gente vê quantos eu me encontro, tá? Eu não tô no campo de e-mail.

**Renato Filippelli:** Ja.

**Ronaldo Dias:** Pera aí. Deixa eu ir pro telefone e fora que é vocês vão ver que é super despadronizado porque tem selfone maiúsculo e celone minúsculo e cellone benefícios. Aí, putz,

**Mateus Alcova:** Caraca, colocaram benefício.

**Ronaldo Dias:** eu acho que ele vai gerando novos, tá?

**Renato Filippelli:** Так.

**Ronaldo Dias:** Porque eu tenho vários.

**Aurelio Saraiva:** É assim, não, para cada lap é uma um contato,

  
  

### 00:22:05

  

**Ronaldo Dias:** É.

**Aurelio Saraiva:** tá?

**Ronaldo Dias:** Ah, então Or,

**Aurelio Saraiva:** Ah, desculpa,

**Ronaldo Dias:** mas confirmado aqui.

**Aurelio Saraiva:** eu eu tava fazer outra coisa aqui, não respondi, gente. Assim, não, não.

**Ronaldo Dias:** Eu não,

**Aurelio Saraiva:** Cada láp cada lap é um é um diferente, tá?

**Ronaldo Dias:** eu não tinha certeza,

**Aurelio Saraiva:** Então,

**Ronaldo Dias:** mas é.

**Aurelio Saraiva:** uma vez que a uma vez que a informação ela ele é a láp, por exemplo, é encerrada e criar outra, né? Aquela aquela informação do contato sempre vai ficar desatualizada para sempre.

**Renato Filippelli:** Bom, eh, de fato a proposta que ele tá com base na lap acho que respondeu.

**Ronaldo Dias:** É,

**Aurelio Saraiva:** Sim,

**Renato Filippelli:** Não,

**Tatiana Nogueira:** Meio ruim isso,

**Renato Filippelli:** fechou não.

**Ronaldo Dias:** então não necessariamente porque muda o produto,

**Renato Filippelli:** Na verdade é

**Tatiana Nogueira:** né?

**Aurelio Saraiva:** é o Cel funciona

**Ronaldo Dias:** né?

**Renato Filippelli:** bom.

**Aurelio Saraiva:** assim.

**Ronaldo Dias:** Eh, e o contato ele tá associado ao produto de certa forma.

**Tatiana Nogueira:** Mas é o mesmo

**Ronaldo Dias:** Então,

**Tatiana Nogueira:** cliente

**Ronaldo Dias:** é, eu concordo, mas traz traz complexidade também usar o mesmo,

  
  

### 00:22:47

  

**Tatiana Nogueira:** MD.

**Ronaldo Dias:** porque se ele fizer duas rodar duas produtos ao mesmo tempo, fica confuso.

**Tatiana Nogueira:** É, mas cadê o MDM?

**Ronaldo Dias:** É. Aí enrosca

**Aurelio Saraiva:** É, mas o isso isso se resolve na no segment na Bra, tá gente? Isso é uma limitação do CR,

**Ronaldo Dias:** tudo.

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** Ah,

**Renato Filippelli:** Tá

**Tatiana Nogueira:** tá ótimo.

**Aurelio Saraiva:** Tá no segment funciona diferente,

**Tatiana Nogueira:** É, a gente não precisa perder tempo.

**Aurelio Saraiva:** tá?

**Tatiana Nogueira:** Customer customer eu. É, customer eu tá sendo um paliativo aqui. Então,

**Aurelio Saraiva:** Tá sendo a dor de cabeça. Quer? Vamos

**Tatiana Nogueira:** é,

**Ronaldo Dias:** É,

**Tatiana Nogueira:** exatamente.

**Aurelio Saraiva:** resolver.

**Tatiana Nogueira:** A gente tá fazendo só para cobrir um buraco ali,

**Ronaldo Dias:** tá? Então, só explicando as características da ferramenta.

**Tatiana Nogueira:** tá bom?

**Ronaldo Dias:** É isso, tá, gente? Por isso que eh sugestão talvez do de tá no atributo, tá? Deixa eu voltar para vocês

**Tatiana Nogueira:** Beleza. Eu peço, eu pedi pro Ivó procurar um de vocês aí para só ver que a gente se a gente vai criar

  
  

### 00:23:28

  

**Ronaldo Dias:** aqui.

**Tatiana Nogueira:** certinho. Valeu, gente. Bom dia.

**Renato Filippelli:** Valeu,

**Ronaldo Dias:** Acho que tinha um outro pós dele aí, né,

**Tatiana Nogueira:** de alta.

**Ronaldo Dias:** galera?

**Tatiana Nogueira:** É,

**Renan Santos:** Ó,

**Ronaldo Dias:** Mas acho que é mais técnico,

**Renan Santos:** o Mas a gente fechou fechou o horário, Gustavo.

**Ronaldo Dias:** né?

**Renan Santos:** Acho que vale puxar uma parte mesmo,

**Tatiana Nogueira:** mas

**Renan Santos:** cara, para uma agenda parte daí, tá?

**Gustavo Bertolino:** É,

**Renan Santos:** Pra gente

**Gustavo Bertolino:** e também é,

**Ronaldo Dias:** É.

**Gustavo Bertolino:** vou vou virar uma parte,

**Renan Santos:** discutir

**Gustavo Bertolino:** acho que interessante o Lucas eh falar com você, Tati, para ele te passar a visão do que foi estruturado aqui,

**Tatiana Nogueira:** tá bom.

**Gustavo Bertolino:** táia?

**Renan Santos:** aí.

**Tatiana Nogueira:** Você abriu uma trad, Gustavo? Põe o Lucas me coloca aí.

**Gustavo Bertolino:** Poxa, eu acho melhor fazer um sing

**Aurelio Saraiva:** Tá,

**Tatiana Nogueira:** Tá bom, demorou.

**Gustavo Bertolino:** primeiro.

**Tatiana Nogueira:** como achar melhor.

**Aurelio Saraiva:** gente, eu já já volto para pro P dele, tá,

**Tatiana Nogueira:** Tá

**Aurelio Saraiva:** Renato?

**Tatiana Nogueira:** bom,

**Gustavo Bertolino:** Então, marca um horário com vocês aí para mostrar a visão mais técnica aqui, pessoal.

**Tatiana Nogueira:** tá bom.

**Gustavo Bertolino:** Valeu,

**Renan Santos:** Beleza,

**Tatiana Nogueira:** Alô.

**Renan Santos:** valeu,

**Tatiana Nogueira:** Valeu,

**Renan Santos:** Вот.

**Ronaldo Dias:** Galera,

  
  

### A transcrição foi encerrada após 00:24:32

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
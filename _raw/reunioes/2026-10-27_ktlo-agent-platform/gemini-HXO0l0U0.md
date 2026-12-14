# **ð Observações**  

 out. 27, 2026

## **KTLO Agent Platform**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Gabriel Mocelin](mailto:gabriel.mocelin@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Mateus Teixeira Castro](mailto:mateus.castro@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [~~Murillo Sampaio Leite~~](mailto:murillo.leite@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br)

Anexos [KTLO Agent Platform](https://calendar.google.com/calendar/event?eid=NW10MjJuMDFmN3I1ODIybGI0Nm0zaW9yb2tfMjAyNjEwMjdUMTQzMDAwWiBpZ29yLm9saXZlaXJhQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?usp=drive_web&tab=t.x07jb55xjqve) 

  
  

### **Resumo**

Reunião de status abordou implantação de tags e testes de produção com alinhamento de cronogramas.  
  
**Status da Implantação e Tags**  
Implementação de variáveis e sistema de tags de custos por agente ocorreu com sucesso. Decisão tomada para iniciar testes de simulação após aprovação.  
  
**Cronograma e Fase Zero**  
Fase Zero foi alinhada para execução imediata com dados de produção. Testes agendados para a parte da tarde.  
  
**Interface Slack e Backoffice**  
Uso do Slack foi avaliado para notificações em tempo real. Planejamento futuro incluiu a criação de uma tela de backoffice.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção de chave única para tags de custo** Adoção de uma única chave para separar e rastrear os custos por tags na aplicação.
  - **Separação granular de contextos e agentes** Estabelecida a separação granular de agentes por tarefas específicas e por contexto de negócio para análise de custos.
  - **Cronograma de implantação da Fase 1** Definição do lançamento da Fase 1 para a próxima semana e da revisão do starter kit na próxima reunião semanal.

  
  

### **Próximas etapas**

  - \[Gabriel Mocelin, Mateus Teixeira Castro\] Testar agentes: Realizar dry run dos agentes em ambiente de produção. Validar fluxos com base na disponibilidade agendada para a tarde.
  - \[Henrique Luiz Sousa\] Alinhar virada: Agendar reunião com a equipe de Collections para alinhar a migração para a nova estrutura. Combinar os próximos passos da desativação do sistema antigo.
  - \[Igor Oliveira\] Enviar resumo: Disparar o resumo dos tópicos abordados nesta reunião no canal de comunicação da equipe.
  - \[Gabriel Mocelin, Henrique Luiz Sousa\] Apresentar starter kit: Demonstrar o starter kit estruturado na próxima reunião semanal. Avaliar a coesão do material e definir a estratégia de comunicação para os demais times.

  
  

### **Detalhes**

**Ajustes de Modelos e Participantes da Reunião**: Igor Oliveira relatou problemas com o comportamento do modelo fornecido por Claudinho e decidiu alterar o esforço para o nível máximo para evitar problemas com tokens. Gabriel Mocelin, Igor Oliveira, Lucas Souza e Henrique Luiz Sousa aguardaram a entrada de Aurélio Saraiva e Mateus Teixeira Castro para iniciar as discussões de status ([00:01:18](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.ajubqidulrgo)). Ficou acordado iniciar a pauta com a chegada de Aurélio Saraiva, considerando que a parte com Mateus Teixeira Castro seria menos onerosa ([00:03:05](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.pkcvo0j2uehe)).

-----

**Status da Implantação e Implementação de Tags de Custos por Agente**: O principal problema discutido foi o bloqueio para subir a aplicação para produção e realizar testes em modo de simulação dry run, dependendo de uma revisão de PRR. Gabriel Mocelin relatou que implementou variáveis de ambiente de produção, modelos de fallback e o sistema de tags para separar custos por agente utilizando uma única chave no Light LLM ([00:04:06](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.cwb6cki33pl1)). Aurélio Saraiva avaliou positivamente a separação de custos por tags e destacou que a estruturação deve ser feita por microtarefas e agentes específicos em vez de envolver times inteiros ([00:05:16](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.ha2rxs3owb67)).

-----

**Granularidade dos Contextos e Controle Gerencial de Custos de Agentes**: Igor Oliveira questionou a possibilidade de manter um controle gerencial para saber quanto custam os agentes associados a um determinado contexto de equipe. Aurélio Saraiva esclareceu que o controle é estruturado em duas dimensões: tags de agentes e tags de contexto, permitindo identificar se um agente pertence ao contexto de outro time ([00:06:21](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.2a005el5exda)). Gabriel Mocelin validou a abordagem, enfatizando a importância de separar os contextos e a granularidade de cada agente ([00:07:39](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.u47ui5gi8buc)).

-----

**Andamento da Fase Zero e Necessidade de Massa de Testes para Collections**: Gabriel Mocelin apontou que a Fase Zero estava pendente da aprovação do PRR, embora Aurélio Saraiva tenha informado que já havia revisado e aprovado o documento. Outro problema levantado por Gabriel Mocelin foi a falta de conhecimento sobre a massa de testes necessária para os agentes de collections existentes, como dados de cartões, contratos ativos e estágios. Mateus Teixeira Castro sugeriu testar com dados de produção, e Igor Oliveira confirmou que não há pendências além da execução do dry run ([00:08:28](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.yk04aakqc39)).

-----

**Alinhamento de Disponibilidade para Testes em Produção com Mateus Teixeira Castro**: Gabriel Mocelin solicitou a disponibilidade de Mateus Teixeira Castro para realizar testes com a aplicação em produção após a aprovação do PRR ([00:10:20](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.pso1qn41m6w3)). Mateus Teixeira Castro confirmou que estaria disponível após as 16:00 horas, pois estava lidando com outras demandas da fábrica de inteligência artificial. Gabriel Mocelin concordou com o horário para conseguir ajustar eventuais problemas na subida para produção antes da sessão de testes ([00:11:20](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.1f65soqwssv1)).

-----

**Virada de Estrutura e Queda na Assertividade dos Agentes de Collections**: Henrique Luiz Sousa propôs realizar uma agenda com a equipe de collections para combinar a virada de canal e acessar a nova estrutura após a conclusão dos testes ([00:12:10](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.yc3j59ihk637)). Igor Oliveira expressou preocupação com a assertividade dos agentes de collections, apontando uma queda acentuada de 80% de taxa de resolução nas semanas anteriores para 35% e 34%, com uma recuperação parcial para 55% na semana atual ([00:13:12](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.1i49ffop0jaq)). Gabriel Mocelin e Mateus Teixeira Castro afirmaram que as aplicações são agnósticas e desconhecem se houve alteração de modelo pelo pessoal de collections ([00:14:20](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.mqjlq1c2ez06)).

-----

**Cronograma da Fase Um e Revisão do Starter Kit**: O andamento da Fase Um foi discutido por Igor Oliveira, Gabriel Mocelin e Henrique Luiz Sousa como um processo em andamento paralelo, com expectativa de finalização até o fim da semana ou início da próxima, dependendo da conclusão dos testes ([00:15:19](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.jp4gvck5ik3k)). Igor Oliveira reforçou o cronograma para divulgar um comunicado cross na semana seguinte e realizar uma reunião síncrona com a liderança de KTLO durante a semana de imperson. Gabriel Mocelin confirmou que o starter kit e a documentação foram ajustados com as pull requests, e Igor Oliveira solicitou a apresentação do material na próxima terça-feira para validação antes do envio do broadcast ([00:16:16](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.dybh8bmz12qq)).

-----

**Ajustes de Clientes Internos e Logs de Aprovação de Planos de Inteligência Artificial**: Aurélio Saraiva perguntou sobre a resolução do usuário consultor, e Gabriel Mocelin respondeu que a equipe trocou para internal client e o PRR do Kong foi habilitado para aceitar essa alteração, removendo o modelo anterior. Sobre a aprovação manual de planos de inteligência artificial via Slack, Aurélio Saraiva questionou a localização do log de quem aprovou ([00:17:34](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.d1jfx1u860pb)). Gabriel Mocelin e Mateus Teixeira Castro confirmaram que o registro e o rastreamento (trace), incluindo o e-mail do usuário do Slack que aprovou, ficam salvos no banco de dados e no Link FS ([00:18:32](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.cz4ydsra3k7w)).

-----

**Controles Futuros de Alçadas de Aprovação para Fluxos Críticos**: Aurélio Saraiva levantou a necessidade futura de implementar controles mais específicos para fluxos críticos, como a liberação de desembolsos em contratos, garantindo que apenas pessoas específicas ou code owners possam aprovar tais tarefas. Gabriel Mocelin comentou que estava pensando em mecanismos para validar se o aprovador pertence ao code owner daquele agente, evitando desorganização entre diferentes áreas. Aurélio Saraiva pontuou que essa evolução não é urgente para o momento atual, mas pode ser implementada posteriormente ([00:19:19](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.w9dvojm4s9z5)).

-----

**Avaliação do Canal Slack como Interface de Usuário e Futuro Backoffice**: Igor Oliveira questionou se o uso do canal Slack como interface de usuário da plataforma é escalável para o dia a dia. Gabriel Mocelin sugeriu que o ideal seria o agente se auto-resolver com alta assertividade para eliminar a necessidade de gatilho manual, mas vê o Slack como uma ferramenta útil para visibilidade de chamados ([00:20:14](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.psxqf1p36e1i)). Aurélio Saraiva complementou que o Slack funciona bem para notificações em tempo real, mas propôs a criação futura de uma tela de backoffice ou torre de controle para gerenciar aprovações, alçadas e intervenções humanas ([00:21:16](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.w3b0ljkb1rn)).

-----

**Resumo Geral e Encerramento da Reunião**: Igor Oliveira sintetizou os pontos acordados: a aprovação do PRR por Aurélio Saraiva, a realização dos testes de collections com Mateus Teixeira Castro à tarde, a previsão da Fase Zero para a semana corrente e da Fase Um para a próxima semana, e a revisão do starter kit na próxima reunião semanal. Gabriel Mocelin confirmou que não havia outros pontos pendentes de seu lado, e Aurélio Saraiva orientou Gabriel Mocelin a executar o comando mestre no Terraform antes do encerramento ([00:22:09](https://docs.google.com/document/d/1_qLsvSYeFRrt3kIOXrVqR9ZYfwVJyL2CvwkHXO0l0U0/edit?ouid=108913238464406425154#heading=h.w9qnlufxuq3h)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9WfZL8J8eeFpZDVVW9pUDxIYOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 27, 2026

## **KTLO Agent Platform - Transcrição**

### **00:01:18**

  

**Gabriel Mocelin:** Buenos dias.

**Igor Oliveira:** Olá. E aí, Gabriel?

**Gabriel Mocelin:** Tudo bom?

**Igor Oliveira:** Bom,

**Gabriel Mocelin:** Show de bola.

**Igor Oliveira:** ainda que chegou essa reunião aqui. Dá um tempinho para turma entrar, hein?

**Gabriel Mocelin:** É isto.

**Igor Oliveira:** É isto. Claudinho, Claudinho tá me tirando do céu. É, deu uma piorada esses dias que eu não sei onde tá vindo, né? Parece que mudou o modelo até.

**Gabriel Mocelin:** Ô louco,

**Igor Oliveira:** Ah, tá viajando aqui, doidão.

**Gabriel Mocelin:** tenta mudar o esforço no

**Igor Oliveira:** Tá no R, pô.

**Gabriel Mocelin:** Max.

**Igor Oliveira:** É.

**Gabriel Mocelin:** Vai,

**Igor Oliveira:** Pode ser sobrando token falar a verdade.

**Gabriel Mocelin:** vai, vai fumar token,

**Igor Oliveira:** É,

**Gabriel Mocelin:** mans.

**Igor Oliveira:** tem uma boa. Vou pô no rai esse porque não tá dando nesse rai não. E era bom o Ri. Tá bom. Tem mais gente para vir aí?

**Gabriel Mocelin:** Eu gostaria muito que o Aurélio viesse

**Igor Oliveira:** Vamos dar, vamos dar minutinhos então pro

**Lucas Souza:** Precisamos do Aurélio. Olha

**Gabriel Mocelin:** Aurélio.

  
  

### **00:03:05**

  

**Gabriel Mocelin:** É,

**Henrique Luiz Sousa:** O Aurélio e o Mateus, pelo que eu tô vendo aqui,

**Gabriel Mocelin:** é.

**Henrique Luiz Sousa:** aceitou,

**Gabriel Mocelin:** Seria bom se os dois viessem.

**Henrique Luiz Sousa:** né?

**Gabriel Mocelin:** Deixa eu ver outra vez.

**Henrique Luiz Sousa:** É.

**Gabriel Mocelin:** O Mateus chegou a me mandar uma mensagem aqui, cara.

**Igor Oliveira:** naur não quer dizer que vai responder. Vou dar um ping. Ah,

**Henrique Luiz Sousa:** Ja.

**Igor Oliveira:** foi invocado.

**Gabriel Mocelin:** Tá aí o

**Lucas Souza:** aí,

**Aurelio Saraiva:** Oi.

**Lucas Souza:** falou três vezes o nome dele.

**Igor Oliveira:** Foi invocado.

**Aurelio Saraiva:** E aí, gente?

**Lucas Souza:** E aí,

**Aurelio Saraiva:** Saí das catacumbas.

**Lucas Souza:** Aurélio?

**Igor Oliveira:** Eu tava abrindo o Slack para te chamar. Vamos começar então. Vocês querem esperar o Mateus?

**Gabriel Mocelin:** dá para ir começando. Acho que a parte com Mateus é um pouco um pouco menor assim. menos onerosa. Eh, vamos lá passar um um status aqui de como estamos, né? Eh, eu tô pela boa, preciso de uma ajuda do Aurélio, eh, do PRR.

  
  

### **00:04:06**

  

**Gabriel Mocelin:** Eh, isso tá travando algumas coisas, eh, pra gente subir pra Prod e efetivamente realizar alguns testes ali dentro em dry run. Aí eu não sei qual que é a disponibilidade do Aurélio para parar uns minutinhos e dar uma olhada, dar uma olhada para isso. Eh, de qualquer forma, eu fui implementando algumas coisas eh aqui do lado e também pegar outras com Mateus, principalmente as variáveis que estavam de ambiente ali de produção, ali tinha fácil, então isso vai acelerar um pouco o processo ali de subida pra produção. Eh, mas é independente do PRR.

**Aurelio Saraiva:** Mhm.

**Gabriel Mocelin:** Então são coisas que tem os combinados ali que o que o Aurel apontou que não teriam a necessidade, mas já vou adiantando esse processo aqui dentro,

**Aurelio Saraiva:** Угу.

**Gabriel Mocelin:** principalmente a questão para pro cutover, né, que é efetivamente matar a outra aplicação lá e essa aqui assumir. E daí a gente tá bem bem encaminhado com isso. Acho que eu já implementei também modelos de fallback agora recentemente e principalmente as questões das tags lá. Aurélio, eu não sei se você tá acompanhando de longe ali a a a trad com o pessoal de machine learning, mas eh a gente decidiu ali para usar uma K só e separar os custos por tags, né?

  
  

### **00:05:16**

  

**Gabriel Mocelin:** Então isso era uma coisa que precisava ser implementada, já tá implementada, tá testada, já testei com as tags, com as credenciais de produção ali do Light LLM e a gente consegue ter uma visão eh mais assertiva ali dos custos por agente. Então isso já também já tá já tá aplicado, que eu acho que era uma coisa que eh tinha uma importância e uma relevância grande.

**Aurelio Saraiva:** Tá? É legal esse ponto de do da separação de tags, tá? Eh, esse é um ponto que a gente precisa estruturar bem e até eh orientar quem tá querendo novos agentes, tá? que eh vou pegar o time de contract aqui de de exemplo Rique. E tipo, não existe, né, um agente de contracts Tá? Não existe agente de contract, né? Existe um agente, olha, um agente que resolve problema de reenvio de de token. Isso é um agente. Ah, eu tenho outro lá que resolve problema de desembolso. Isso é outro agente, sabe? Tá tudo dentro do escopo de de contract, mas cada um deles é um agente, tá?

  
  

### **00:06:21**

  

**Aurelio Saraiva:** Só pra gente eh porque é muito fácil. Eh, vamos colocar tudo no mesmo bolo. Eh, o time de contract é o é um agente, né? Eh, não, né? Ou seja, o time de contract tem vários agentes para cada tarefa pequena, né? E isso é importante separar. Por quê? Tá? Porque na hora que a gente tiver analisando os custos ali, a gente vai dizer: "Cara, olha, o agente de triagem de contract relacionado a tal coisa, é ele que tá gastando token, mas não é o agente de click sign de contract que tá que tá comendo token, né? Então é importante é só essas separações aí, tá? No começo precisa de um pouco mais de de acompanhamento no dia a dia para quem tá querendo novos agentes ali, tá? Mas depois que tá instrumentaliz instrumentalizado dentro da aplicação, eh, depois sai meio que natural, né?

**Igor Oliveira:** Ô, ô, Aurélio, e concordo super aqui com esse ponto e mas uma dúvida, eh, daria pra gente ter um controle ou seria possível ter um controle, mesmo que gerencial, por mais que seja o custo do agente, controle de quais agentes estão em que contexto para eu poder saber falar os agentes de contracts custam tanto?

  
  

### **00:07:39**

  

**Aurelio Saraiva:** Ah, tá.

**Igor Oliveira:** Por exemplo,

**Aurelio Saraiva:** Não,

**Gabriel Mocelin:** Ei,

**Aurelio Saraiva:** mas aí aí não é os agentes de contracteramente, tá? Ou seja, eh, tem as tags ali do agente, tá? E tem uma tag de, tá?

**Igor Oliveira:** ah,

**Aurelio Saraiva:** Aí o,

**Igor Oliveira:** perfeito.

**Aurelio Saraiva:** ou seja,

**Igor Oliveira:** Duas dimensões.

**Aurelio Saraiva:** isso, quem que aer?

**Igor Oliveira:** Tá bom.

**Aurelio Saraiva:** Por quê?

**Gabriel Mocelin:** isso

**Aurelio Saraiva:** que esse agente ele pode mudar de aula. Beleza? Talvez esses dois agentes a gente descubra que é contexto de outro time, tá?

**Gabriel Mocelin:** foi validado também, tá? Eh,

**Igor Oliveira:** Tá bom.

**Gabriel Mocelin:** eu acho que o ponto do Aurélio é separar contextos e a granularidade dos contextos. contextos contractos, agente X, Y,

**Igor Oliveira:** Não,

**Gabriel Mocelin:** Z com seus contextos efetivamente.

**Igor Oliveira:** tá melhor cenário. Menor,

**Aurelio Saraiva:** M.

**Igor Oliveira:** melhor cenário. Aí, aproveitando o embalo aqui, o Gabriel, um passinho de lado ou para trás aqui na tua fala, eh,

**Gabriel Mocelin:** Claro.

**Igor Oliveira:** fase zero, que é aquela fase em que eu entrego a plataforma eh agnóstica e collections, onde estamos.

  
  

### **00:08:28**

  

**Gabriel Mocelin:** Beleza. Falta uma aprovação ali do PRR do junto com o Aurélio e Hum.

**Aurelio Saraiva:** Já aprovei.

**Gabriel Mocelin:** Ó, que rápido.

**Aurelio Saraiva:** Eu eu já eu já tinha revisado, tá? Não tinha aprovado ainda.

**Gabriel Mocelin:** Ah, tá beleza.

**Aurelio Saraiva:** Ja.

**Gabriel Mocelin:** Eh, e outro ponto é massa de testes dos agentes de collections, tá? Eh, eu não conheço, eu e time de componentes não conhecemos o que efetivamente é necessário para testar os agentes que já existiam de collections. exemplo, eh, um um um card, eu preciso ter uma person, eu preciso ter um contrato ativo, eu preciso ter o qu em stage, eu preciso dessa massa de teste,

**Igor Oliveira:** Não, não. Perfeito.

**Gabriel Mocelin:** não se e eu preciso fazer o teste para habilitar isso como fase zero.

**Igor Oliveira:** Mas tá ótimo. Mas a gente falou isso semana passada. O

**Gabriel Mocelin:** É, aí eu falei com o Mateus, aí o Mateus falou que tava testando com dados de Prod. Aí a gente vai tentar fazer um dry run em produção com esses dados,

  
  

### **00:09:20**

  

**Igor Oliveira:** Ah,

**Gabriel Mocelin:** entendeu?

**Igor Oliveira:** tá. Não tem pendência aqui.

**Gabriel Mocelin:** Eh,

**Igor Oliveira:** Uma questão de executar.

**Gabriel Mocelin:** vamos, vamos ver. Eu vou char. Por isso que o Mateus seria legal se ele tivesse presente pra gente já combinar o jogo com ele. Pô, Mateus, vou precisar de uma hora do seu dia aí pra gente vir fazer esses testes. Agora com o PRE, a gente já ia fazer umas maracutaia de setar em stage valores de produção pra gente conseguir bater ali. Mas como o Aurélio conseguiu ali fazer e aprovar e já vai provisionar o o Cleditas init, a gente já consegue fazer em com Dry Run, mais fácil.

**Igor Oliveira:** Tá. Eu deixa eu pegar aqui os teoricamente ele tá livre. Eu vou dar um ping lá, mas não sei se ele vai me ouvir, tá? Se ele consegue entrar para entrar, matar essa.

**Gabriel Mocelin:** Aí acho que tem só agora bloqueando que o pessoal puxou agora um pouquinho, 5 minutos antes de entrar, que é a questão de um estádio do restorey de do banco ali com DBRE.

  
  

### **00:10:20**

  

**Gabriel Mocelin:** Eh, aí tem que ver os usuários only e tudo mais, as réplicas. Então tem tem um processinho um pouquinho chato ali, mas eh tô no aguardo, mas parece que o pessoal puxou agora com a Ludmila ali.

**Igor Oliveira:** Ele me respondeu. Deixa eu ver se ele vê.

**Gabriel Mocelin:** Ô Mateus tem boa.

**Mateus Teixeira Castro:** Ó,

**Igor Oliveira:** Ah, aí, Mateus,

**Mateus Teixeira Castro:** perdão,

**Igor Oliveira:** vou te chamando aqui.

**Mateus Teixeira Castro:** gente,

**Gabriel Mocelin:** Eh,

**Mateus Teixeira Castro:** esqueci da

**Gabriel Mocelin:** Mateus, super rápido. Eh, em relação à aquelas questões dos testes, a gente queria ver contigo tua disponibilidade para hoje de tarde. O Aurélio acabou de aprovar o PRER. que a gente vai conseguir subir a aplicação para você tá todas as variáveis ali que você me passou e pra gente fazer um teste de Run mesmo, eh, de todos aqueles agentes, daqueles sete agentes, né? O o oitavo agente é a triagem efetivamente, né?

**Mateus Teixeira Castro:** É, ele pode até descartar ele,

**Gabriel Mocelin:** Tá bom.

**Mateus Teixeira Castro:** talvez. É, se bem que a triagem não não é descartada porque ela vai ela meio que a gente tava utilizando ele para para quando não era do nosso para qual time que a gente tinha encaminhar, né?

  
  

### **00:11:20**

  

**Mateus Teixeira Castro:** Mas mas enfim.

**Gabriel Mocelin:** Boa. Eh, você tem disponibilidade à tarde? Posso mandar uma agenda?

**Mateus Teixeira Castro:** Cara, deixa eu ver. Acho que sim.

**Gabriel Mocelin:** Pelo que eu vi tem, mas não sei, né?

**Mateus Teixeira Castro:** Tem, tem,

**Gabriel Mocelin:** Você tinha algum outro plano?

**Mateus Teixeira Castro:** tenho. É, é o horário. Tenho. É que a gente tá correndo aqui com outra coisa aqui da de A factory aqui, mas dá sim.

**Gabriel Mocelin:** É, se tem algum horário que fica, sua preferência, fica bem de boa, tá? Eh, eu sei que você já tá com outros contextos, a gente se adapta aqui. Não, não tem problema nenhum. Eu vou pós essa esse papo aqui já vou começar sobre tudo para paraa produção.

**Mateus Teixeira Castro:** Tá, pode ser. Yeah. Após as à as 16, acho que após 16 vai tá tranquilo, que eu já vou ter conseguido adiantar bastante coisa aqui.

**Gabriel Mocelin:** Fechou, fechou. Acho que dá tempo de eu ajustar qualquer problema que eu tenha ali em na subida pra produção.

  
  

### **00:12:10**

  

**Gabriel Mocelin:** Até lá.

**Mateus Teixeira Castro:** Че?

**Gabriel Mocelin:** Boa. Acho que com com o Mateus era isso, era muito mais a disponibilidade e conhecimento dos fluxos ali com ele.

**Igor Oliveira:** Tá, obviamente que vai ter uma questão de teste aqui, eh, ah, e ver se o teste vão vão dar certo ou não. Não, mas tô tô trabalhando com a expectativa de amanhã.

**Gabriel Mocelin:** Sim.

**Igor Oliveira:** Não.

**Gabriel Mocelin:** Eu não sei se o Henrique ia falar o que eu ia falar, mas eh segue aí.

**Henrique Luiz Sousa:** É boa. Eh, acho que após a gente fechar os testes e ver que tá tudo certo,

**Gabriel Mocelin:** He.

**Henrique Luiz Sousa:** a gente vai precisar eh fazer a virada, né, do que tá no ar agora para essa nova estrutura. E aí talvez um alinhamento também com o pessoal de collections, né, que tá fazendo o tratamento do desses cards, né? Então, acho que vai mudar canal para eles utilizar, para eles acessarem, né? E o restante do processo é o mesmo, mas acho que vale a gente alinhar até paraa necessidade deles de evolução ali do dos agentes.

  
  

### **00:13:12**

  

**Henrique Luiz Sousa:** Então,

**Igor Oliveira:** É,

**Henrique Luiz Sousa:** próximo passo,

**Igor Oliveira:** esse é um

**Henrique Luiz Sousa:** puxar uma agenda com eles, combinar certinho a virada e descer um e sobre o outro.

**Igor Oliveira:** tá, deve ser essa semana, entendo, né?

**Henrique Luiz Sousa:** É, eu acho que a gente, dependendo da disponibilidade deles, a gente consegue já puxar o quanto antes, né? até de repente amanhã ali à tarde.

**Igor Oliveira:** Tá bom. Aí vocês coordenam, mas aí entro nesse nesse ponto eh antes de avançar para outra pergunta, a assertividade do agente de collections me preocupou bastante porque agora eu tô vendo essa semana já reagiu, mas tava bem baixa. Eh, tava tipo, quer ver? Vou mostrar para vocês. A gente tava no no período da migração ali, não sei o que aconteceu, tá? Mas a gente meio que se arrastou ali na metade do que a gente tava fazendo antes. A gente chegou a bater 80% de de selfing collections.

**Gabriel Mocelin:** Eu

**Igor Oliveira:** A gente nas duas últimas nas duas semanas anteriores a gente ficou em 35, 34. Essa semana voltou para 55, ainda assim é abaixo.

  
  

### **00:14:20**

  

**Igor Oliveira:** Isso é natural nessa migração ou aconteceu alguma coisa exógena que que levou isso?

**Gabriel Mocelin:** acho que elas são muito separadas, tá? Eu não sei o que o se o pessoal mudou ali ou se foi alterado o modelo ou efetivamente, mas elas são completamente agnósticas uma da outra, que a nossa aplicação nem tá, ela não tá resolvendo nada.

**Igor Oliveira:** Não, mas é de collections, tá?

**Gabriel Mocelin:** A de collection, sim. E daí não sei se o Mateus ainda tem um contexto em relação a isso. Tô a mais próxima aqui para responder

**Igor Oliveira:** Entendi.

**Mateus Teixeira Castro:** É, eu não sei se o pessoal mexeu alguma coisa lá.

**Igor Oliveira:** Tá bom. Eh, bom, só para ficar de ponto de atenção pra hora componentes entrar.

**Aurelio Saraiva:** M.

**Igor Oliveira:** Se a gente vê um comportamento parecido aqui, talvez tenha alguma coisa nos modelos que a gente tá usando, sei lá. Eh, mas vamos acompanhar então. Aí me dá me dá o gancho para outra pergunta. Collections meio caminho andado. Estamos acabando. Components. Estávamos esperando na sexta.

  
  

### **00:15:19**

  

**Igor Oliveira:** Fico menos otimista dado que a gente não subiu a fase zero ainda. Qual a expectativa da fase um? Daí está rolando paralelo ou não? Não estamos fazendo nada fazendo.

**Gabriel Mocelin:** É, tá rolando em paralelo. A gente tem muita coisa encaminhada ali. O, eu acho que se a ideia do do Gabriel que tava puxando mais essa fase, essa fase um, é finalizar até amanhã, eh, se a gente conseguir, porque tem bastante coisa que já dava para ir adiantando, sabe?

**Igor Oliveira:** Tá bom.

**Gabriel Mocelin:** que não dependia disso,

**Igor Oliveira:** A gente entra aqui.

**Gabriel Mocelin:** mas assim é algo muito não vamos nem tratar como conservador, vamos tratar essa prazo como muito agressivo, inclusive.

**Henrique Luiz Sousa:** É só é tem ressalva, né, que ele tá fechando o desenvolvimento, ele tá abrindo as PRs e aí a gente ainda tem a dependência de fazer os testes.

**Gabriel Mocelin:** É exato.

**Henrique Luiz Sousa:** Então eu diria que até vai, sei lá, o fim da semana ali, o começo da próxima, a gente consegue eh subir alguma coisa ali já, né? fechar.

  
  

### **00:16:16**

  

**Igor Oliveira:** Pode,

**Henrique Luiz Sousa:** Eu não diria fechar, mas já ter algo na plataforma.

**Igor Oliveira:** tá? Ah, estamos dentro do cronograma. Lembra que a gente falou algumas semanas atrás aqui, nosso combinado era realmente ficar nessa semana para na semana que vem soltar um comunicado mais cross aqui e na semana do imperson fazer uma reunião síncrona na nossa KTLO eh leadership. Eu acho que estamos dentro do do esperado por enquanto. Eh, dúvida. Fase um. Fase um subindo. Eh, vocês já têm estruturado o material starter kit, tudo bonitinho para que os outros comecem a vir ou ainda vamos ter que desenvolver essa parte? Não tá no no cronograma ainda?

**Gabriel Mocelin:** A gente tem, inicialmente, tem conforme as PRs foram evoluindo, a gente foi, eu fui ajustando o starter kit ali, a documentação. É, mas acho que vale vale fazer mais uma rodada ali para ver se tá tudo coeso com com o que a gente já evoluiu.

**Igor Oliveira:** Tá na terça que vem,

**Gabriel Mocelin:** Assim, a gente foi se preocupando com isso.

**Igor Oliveira:** então vamos combinar de vocês mostrarem ele aqui pra gente vê-los junto, vê-lo junto e aí já combinar quando que a gente solta a o o broadcast aí para todo mundo aí, Aurélio,

  
  

### **00:17:34**

  

**Gabriel Mocelin:** Sì.

**Igor Oliveira:** você puder estar aqui para para avaliar com a gente também acho que seria bem positivo.

**Aurelio Saraiva:** Tá. Eh, eu ia perguntar eh não sei se se a gente viu lá na trad lá, não consegui acompanhar todo, né?

**Igor Oliveira:** F.

**Aurelio Saraiva:** Como é que a gente resolveu a questão do usuário do consultor E

**Gabriel Mocelin:** A gente trocou para internal client.

**Aurelio Saraiva:** ah,

**Gabriel Mocelin:** O pessoal,

**Aurelio Saraiva:** eu tô comendo.

**Gabriel Mocelin:** o o pessoal de collections, eh, eh, entendeu que que não não teria problema ele e daí o Per do Kong foi habilitado ali para aceitar a internal client naquelas voltas.

**Aurelio Saraiva:** Tá,

**Gabriel Mocelin:** Aí a gente removeu completamente.

**Aurelio Saraiva:** tá. Mas aí a a a aprovação vem viack, né, manualmente de alguma de algum dev, né, ou de alguma pessoa da operação, né, que vai aprovar o a execução do plano, né,

**Gabriel Mocelin:** Sim, isso não muda.

**Aurelio Saraiva:** isso isso não muda, tá?

**Gabriel Mocelin:** Isso eu

**Aurelio Saraiva:** o log de quem aprovou. Isso tá onde?

**Gabriel Mocelin:** acredito que fica dentro do do banco, tá?

  
  

### **00:18:32**

  

**Aurelio Saraiva:** Ah,

**Gabriel Mocelin:** Eh,

**Aurelio Saraiva:** tá.

**Gabriel Mocelin:** se não me falha a memória,

**Aurelio Saraiva:** Mas a gente tem Mas a gente tem no banco, então assim, a gente tem o log, né? Ou seja, de quem é foi o usuário de Slack, né? Que fez o approp,

**Gabriel Mocelin:** que aprovou o plano da IA.

**Aurelio Saraiva:** tá? Fechou?

**Gabriel Mocelin:** Isso.

**Aurelio Saraiva:** Então, se a gente aí, tá tudo bem, tá? Acho que não precisa mais entrar tanto os mecanismos aí,

**Gabriel Mocelin:** O Mateus pode confirmar que eu não cheguei a acessar os bancos ainda.

**Aurelio Saraiva:** sabe? Nesse momento, né? Uhum.

**Mateus Teixeira Castro:** Esse log vocês chegaram a mexer nele porque tava também tava salvando também no Link FS. Ela tinha o se não mexer no tom continuar salvando lá. Eh,

**Gabriel Mocelin:** A princípio não mexemos nesse nesse procedimento assim.

**Mateus Teixeira Castro:** porque lá fica salvo. Vou lá fica salvo o trace também. Tem todo o trace de quem aprova. Então, tem o o e-mail de quem aprovou ali, vai precisar olhar depois.

  
  

### **00:19:19**

  

**Aurelio Saraiva:** Bom, aí mais para frente a gente coloca eh controles mais específicos. né, do tipo, cara, quem que tá aprovando, cara? Essa pessoa que tá aprovando esse um fluxo crítico, por exemplo, pegar o exemplo do do o contract novamente, né? Eh, liberar desembolso, né? Tem um agente caterola lá para liberar o desembolso lá de pagamento, né? Qualquer um pode aprovar, não, né? Só o tal ou algumas pessoas específicas que poderiam aprovar essa tarefa do do agente,

**Gabriel Mocelin:** É,

**Aurelio Saraiva:** né? Eh, não precisa se preocupar agora,

**Gabriel Mocelin:** eu eu tava viajando nisso.

**Aurelio Saraiva:** tá? assim, não precisa se preocupar agora, mas é algo que dá para evoluir depois se alguém questionar assim de cara, qualquer um pode aprovar. Não, teoricamente sim, mas dá para evoluir, sabe?

**Gabriel Mocelin:** Era uma coisa que eu tava viajando ali, eh, se ele conseguiria validar quem tá aprovando, se tá dentro do code owner daquele agente, sabe? Eh, de alguma forma eu tava pensando em situações como essa, porque daqui a pouco a gente tem, sei lá, cinco áreas dentro ali e daí um começa a aprovar o do outro, já começa a virar uma bagunça.

  
  

### **00:20:14**

  

**Gabriel Mocelin:** Claro que eu eu entendo que a gente vai ter um bom senso de não aprovar eh agentes que não a gente não tenha contexto, né? Eh, a gente engenharia acreditas como todo, mas é bom ter algumas travas em relação a isso para quem efetivamente tá provando o plano daquele agente, né? Quem tem esse contexto

**Igor Oliveira:** Pegando carona aqui, cri percepção de vocês. Eu vi na solução que o Slack é o canal, né? Slack é o canal, a interface de uso do do da plataforma. É melhor o o ex assim? É é é usável pro dia a dia, é escalável o Slack ou a gente já tá pensando em outra coisa?

**Gabriel Mocelin:** por hora? Não, no máximo que eu que que eu que eu pensei aqui, que é se entender como a gente tá com assertividade muito alta,

**Aurelio Saraiva:** Угу.

**Gabriel Mocelin:** é nem precisar ter o gatilho de acionar ele manualmente.

**Igor Oliveira:** Não,

**Gabriel Mocelin:** Ele se autoresolve o máximo.

**Igor Oliveira:** mas acho que eventualmente Mas acho que eventualmente isso não vai sumir assim, a gente vai ter que ter uma interface de contato com um agente de alguma maneira, eh, em algum transbordo.

  
  

### **00:21:16**

  

**Igor Oliveira:** Não sei se isso não vai existir. É, é o Slack mesmo. É uma dúvida honesta que eu não sei. É, é.

**Gabriel Mocelin:** Eu vejo o Slack como uma possibilidade da visibilidade eh dos chamados também. Eh, não acho que seja a pior UI aqui, mas também não sei o que seria melhor nesse momento, sabe?

**Aurelio Saraiva:** É,

**Gabriel Mocelin:** Enfim.

**Aurelio Saraiva:** eu acho que em algum momento a gente deve ter talvez algum alguma tela de backoffice interagido, tá, com a lista de tudo que tá rolando, sabe? Eh, e aí sim, né? Eu tenho controle de aprovação, tenho alçadas, né? Dá para acompanhar, tipo, eh, delegar para humano ou até escrever alguma alguma coisa pro gente eh trocar o curso do que ele deveria fazer. Então, dá para evoluir, tá? Eu acho que eu dá para criar um precofice depois aí que permite tipo ser uma torre de controle,

**Igor Oliveira:** Entendi.

**Aurelio Saraiva:** né?

**Igor Oliveira:** É,

**Aurelio Saraiva:** Como a gente tem falado bastante aí no em algum momento, né?

**Igor Oliveira:** não.

  
  

### **00:22:09**

  

**Igor Oliveira:** Legal. Bom ponto.

**Aurelio Saraiva:** E os leque para notificações real time, né? Porque ninguém tá com a tela o tempo inteiro aberta, né? Então o Slack funciona bem para notificar rápido, né?

**Igor Oliveira:** É, vamos botar a turma pausar também. A gente pegando percepção do dia a dia, né? E aí a gente, mas acho que é um bom caminho mesmo. Legal. Tá bom. Ó, eu tô escrevendo aqui o resuminho do que a gente falou e vou disparar no canal. Mas tínhamos pendência de aprovação com Aurélio que foi resolvida. Temos pendente o teste eh de collections, mas o Mateus já vai ajudar a gente à tarde. Eh, a previsão, então, fase zero ainda essa semana, fase um já tô setando aqui paraa semana que vem, tá? Pra gente ter eh algum algum uma confiança no na data. Eh, e na próxima semanal desta edição aqui, desta reunião, compromisso da gente ver o starter kit. Então, traga o material mais redondo que tiver e a gente a partir daí combina como vai ser o broadcast para todos os times. A ideia é na semana que vem a gente fala: "Turma, tá valendo, façam fila, eh, a gente organiza aqui o o Gabriel, como é que ele vai se se se dispor ali para ajudar quando for necessário e boa." E na outra semana a gente faz uma uma apresentaçãozinha para fazer lá eh no inerson pra turma toda se engajar, tá? Tem alguma coisa que eu deixei passar aqui? Resumar. Eh, tá bom.

**Gabriel Mocelin:** Boa.

**Igor Oliveira:** Beleza. Mais alguma coisa? Vamos, vamos só.

**Gabriel Mocelin:** Acho que é isso do meu lado. Isso.

**Igor Oliveira:** Deixa turma. Valeu, hein? Ô, Aurélio, me dá um minutinho.

**Gabriel Mocelin:** Ah, Aurélio rodou já o init. Beleza,

**Aurelio Saraiva:** Já dá o mestre no terra lá.

**Gabriel Mocelin:** obrigado. Fechou. Yeah.

**Igor Oliveira:** Valeu,

**Lucas Souza:** Alô Oh.

**Mateus Teixeira Castro:** Valeu,

**Henrique Luiz Sousa:** Valeu,

**Mateus Teixeira Castro:** pessoal.

**Henrique Luiz Sousa:** gente.

  
  

### **A transcrição foi encerrada após 00:24:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

 out. 1, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjEwMDFUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?usp=drive_web&tab=t.i9vhij5xjm49) 

  
  

### **Resumo**

Revisão de épicos e alinhamento de fluxos via inteligência artificial com foco em entregas  
  
**Organização de épicos e fluxos**  
Discussão sobre a criação de testes sob responsabilidade do desenvolvedor. Mapeamento do fluxo de ofertas e validação de quitação.  
  
**Arquitetura e tratamento de dados**  
Esclarecimento sobre a execução sequencial do orquestrador e integração do saldo devedor. Decisão de priorizar o fluxo principal sem complexidades extras.  
  
**Distribuição de tarefas e foco**  
Alinhamento da distribuição de tarefas com foco no regime de sniper. Incentivo ao desenvolvimento de perfil full stack.

  
  

### **Decisões**

## **Alinhada**

  - **Atribuição de tarefa com refluxo** Ficou definido que Renan pegará a tarefa com o refluxo por estar mais completa.
  - **Remoção de tratamento de alteração** O grupo decidiu remover o tratamento de alteração de valor do boleto para evitar confusões e geradores de teste desnecessários no momento.
  - **Foco único em demandas e restrição** O time adotou a diretriz de focar em uma demanda por vez, restringindo a atuação do sniper estritamente a itens de suporte e tarefas puramente técnicas, sem puxar demandas paralelas do board.

  
  

### **Próximas etapas**

  - \[Renan Santos\] Criar tarefa fluxo: Criar uma tarefa para a alteração do fluxo de atendimento comercial e liberação conforme o desenho validado.
  - \[Renan Santos\] Criar tarefa IQ: Criar tarefas para a parte de conteúdo sobre IQ conforme a necessidade identificada no refinamento.
  - \[Mateus Alcova\] Implementar alterações de texto: Realizar as mudanças de cópia no front-end conforme as especificações do Figma. Ajustar a lógica de exibição baseada nas categorias de financiamento e débitos.
  - \[Gustavo Bertolino\] Modelar fluxo no orquestrador: Desenvolver a modelagem do novo fluxo de dados no orquestrador para integrar as informações de financiamento e débitos.
  - \[O grupo\] Definir escopo da tarefa: Documentar as diretrizes e regras de negócio no Jira para orientar a implementação das alterações dinâmicas de texto. Especificar as condições de exibição para cenários de débitos e financiamento.

  
  

### **Detalhes**

  - **Revisão de Épicos e Configuração de Prompts de Inteligência Artificial**: Tatiana Nogueira e Renan Santos discutiram a organização de épicos no Jira e a geração de contexto a partir de conversas de refinamento utilizando inteligência artificial, decidindo que a criação de testes ficará sob responsabilidade de quem desenvolver as tarefas.
  - **Mapeamento do Fluxo de Ofertas e Edição de Propostas**: Renan Santos apresentou o andamento das tarefas pendentes para a liberação zero, detalhando o fluxo que abrange desde a inserção do valor do veículo e análise de formalização até a tarefa comercial, cadastro de boleto no back-office, envio e revisão de propostas ([00:01:00](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.mqubivi3m95h)).
  - **Regras de Validação de Quitação e Retorno por Edição de Proposta**: Renan Santos e Gustavo Bertolino debateram se a edição de propostas deve exigir nova validação de quitação ou seguir diretamente para assinatura, concluindo que o sistema precisa garantir a verificação de quitação para liberação caso ocorram alterações ([00:05:06](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.30o6k9u057vm)).
  - **Ajustes no Fluxograma e Tratamento de Refluxo Comercial**: Raul Sobota explicou a criação de caixas específicas para refluxo em casos de divergência de valores, e Renan Santos alinhou a necessidade de representar etapas novas no diagrama para refletir com clareza o comportamento do orquestrador ([00:07:57](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.7rhz6t5k2sif)).
  - **Validação de Boletos e Tratamento de Divergências de Valores**: Renan Santos destacou que a validação de boletos é realizada pela formalização interna antes de passar para a BSP na etapa de desembolso, e optou por descartar o tratamento complexo de juros por atraso de 30 dias neste escopo para evitar complexidade desnecessária ([00:10:31](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.uqqz0ndidyvc)).
  - **Etapas de Desembolso pela BSP e Verificação de Gravame**: Gustavo Bertolino e Vinicius Rodrigues esclareceram que a quitação do boleto ocorre nos bastidores durante o desembolso gerenciado pela BSP, enquanto a verificação de quitação identifica gravames ativos e se a pessoa cliente informou quitação de forma automática ou manual ([00:14:09](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.7j92tv4apx9)).
  - **Arquitetura do Orquestrador e Execução Sequencial de Estados**: Vinicius Rodrigues explicou que o orquestrador opera de maneira sequencial sem olhar para o histórico passado, validando se há quitação através de uma condição simples baseada em dados preenchidos, sem necessidade de subfluxos complexos ([00:17:37](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.93buv6c1oxeh)).
  - **Integração do Saldo Devedor e Regras da Tela de Ofertas**: Renan Santos detalhou a tarefa de integração do saldo devedor onde o proposal busca dados de aquisição para retornar ao front-end, atualizando a visualização do valor mínimo na tela de ofertas ([00:23:47](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.ckzotvhpzhl2)).
  - **Tratamento de Exceções de Saldo Devedor e Criação de Tarefas**: Mateus Alcova levantou cenários onde o saldo devedor excede o valor liberado, e Renan Santos ponderou que casos extremos são raros no momento e não devem entrar no escopo atual, priorizando o fluxo principal e o uso de métricas analíticas ([00:26:21](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.glpvlru5cenp)).
  - **Atualização de Disclaimers e Cópias na Tela de Veículos**: Raul Sobota apresentou alterações de texto e disclaimers personalizados para cartões de veículos com financiamento ativo e débitos vencidos, especificando quando exibir mensagens sobre quitação parcial com o crédito ([00:32:50](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.lyw3gxjk3f8j)).
  - **Divisão de Tarefas entre Back-end, BFF, Front-end e Uso do Figma**: Mateus Alcova, Renan Santos e Raul Sobota discutiram a divisão de tarefas entre front-end, BFF e back-end, avaliando o uso de links de nós do Figma com anotações para orientar a inteligência artificial na implementação de textos dinâmicos ([00:37:39](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.cnbwdn6bhhim)).
  - **Atribuição de Tarefas e Foco no Regime de Sniper**: Renan Santos alinhou a distribuição de tarefas pendentes para Gustavo Bertolino e Mateus Alcova, reforçando a diretriz de focar o regime de sniper estritamente em tarefas de alerta e monitoramento, evitando puxar demandas paralelas do board para garantir maior foco nas entregas ([00:43:23](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.846hbrkekms)).
  - **Evolução para Perfil Full Stack e Compartilhamento de Contexto**: Gustavo Bertolino e Renan Santos debateram a importância de desenvolver perfis full stack em todas as pessoas da equipe para transitar entre back-end e front-end, reduzindo dependências e facilitando o compartilhamento de contexto técnico e de sistemas ([00:48:07](https://docs.google.com/document/d/1qI9uPg3uebeFg61TaHXmf6v2x9yEnxtPcXFLbTjfMpk/edit?ouid=108913238464406425154#heading=h.fgif7hi3j0zb)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=w4B4oB-JGqedgpJcia92DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 out. 1, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Tatiana Nogueira:** eu não sei se foi certo não. Ah, foi sim, foi certo, né, pessoal? Não, não foi o certo. Deixa eu mandar o certo. Tá difícil.

**Renan Santos:** mandou um wick aqui de

**Tatiana Nogueira:** Agora vai. Vamos ver. Agora vai. Aí.

**Renan Santos:** Ah, que ficou comor, por isso que eu não tô achando. Não tá no projeto L,

**Tatiana Nogueira:** Eu

**Renan Santos:** mas ele criou com o mesmo nome do outro época que a gente tava.

**Tatiana Nogueira:** coloquei melhorias para zero.

**Renan Santos:** Ah, melhoria boa. O outro tava só zendo.

**Tatiana Nogueira:** Ah,

**Renan Santos:** Beleza. Meu namorado aqui que foi gerado ali, ele já pegou o contexto da conversa de do refinamento.

**Tatiana Nogueira:** eu pedi para usar.

**Renan Santos:** Eu imagino que ele só não criou testes ainda, né? É.

**Tatiana Nogueira:** É, eu não pedi para criar.

**Renan Santos:** Beleza.

**Tatiana Nogueira:** quer que eu peça aqui na

**Renan Santos:** Acho que não,

**Mateus Alcova:** Acho que é melhor.

**Renan Santos:** porque é o o deve ficar responsável ali já puxa,

  
  

### **00:01:00**

  

**Mateus Alcova:** É,

**Tatiana Nogueira:** Tá bom.

**Renan Santos:** já cria as testes que já coloca o contexto já final.

**Mateus Alcova:** é.

**Renan Santos:** Mas mais que a gente tem aqui então? Release zero tela de ofertas e vi que do bedor. Essa aqui tem, mas deixa eu dar uma olhada no épico. Vou abrir os dois aqui. O atual t que acho que tá nele lá. Aí eu movo para cá. qualquer coisa pegar daqui então o que que a gente tem pendente aqui ainda. Ah, são essas duas aqui, ó. Ah, eu não consigo mover daqui é mais rápido. Eu vou fazer uma de galeria. Então são essas duas tesques lá que são as primeiras que a gente colocou. Tem mais uma lá que dá para marcar check porque acho que é a que o Gustavo subiu. Deixa eu voltar aqui. Essa aqui já tá feita. Não vou nem trazer para cá. Que é cor. do Aí a gente tem ainda para criar a do a muda.

  
  

### **00:02:58**

  

**Renan Santos:** do fluxo lá, tá? Mover o atendimento comercial. Acho que o foco aqui é isso, tá? Essa relise um da relase zero, a gente já tem as duas tes criadas. Acho que o que faltou aqui, só a gente vai olhar no fama daqui a pouco. Essa aqui tem uma uma dependência ali de layout que a gente vai confirmar. A outra já tava pronta, não tem muita dependência. Se eu não me engano, essa aqui eu já criei com contexto técnico, tá? Deixa eu ver se ela tem os arquivos aqui mesmo. É, ela já tá até marcando os arquivos end point. Então, ah, talvez seja mais tranquila para já pegar ali, já pular algumas steps sem pleno. Então, sem pleno não, sem que vem antes do pleno que eu esqueci o nome, mas eu vou olhar pro fig. Então, o que a gente definiu é eu vou pegar o com refluxo aqui que ele vai estar mais completo, tá? Ah, boa. Pegou o fluxo inteiro usuário informa valor de Q. Perfeito.

  
  

### **00:04:04**

  

**Renan Santos:** Na tela de oferta a gente, valor estimado pode ser atualizado, mas a gente teria aqui na tela de oferta, achei que eu tava editando, a gente teria aqui o a o valor que a pessoa informou ali para uma tela de oferta mais o dister que eu convida daqui a pouco no layout, a vi de documentos, a análise de formalização que confirma o IQ, seja automático ou seja manual. A gente vai paraa tarefa comercial, que é para fazer coleta e cadastro. A gente já cadastra o boleto no na no backoffice. Boleto enviado. Sim. Reisando proposta. Valor correto de financiamento. O cliente vai ajustar. Se ele editar a proposta, que acho que é esse aqui, né? Eh, volta para análise de formalização. Eh, put, isso aqui é um bom ponto, tá? Como é que a gente vai fazer esse esquema aqui de juntar as duas coisas? Porque eu posso ter, não sei se hoje já deve ter, né? Mas só para entender aqui, se a pessoa edita proposta, volta paraa formalização.

  
  

### **00:05:06**

  

**Renan Santos:** Se ela confirmar de formalização, eu não preciso passar por aqui, né?

**Gustavo Bertolino:** É,

**Renan Santos:** Eu deveria,

**Gustavo Bertolino:** vai rodar o rodaria a validação de o step de validar IQ de novo, né?

**Renan Santos:** é que não tá ele, mas beleza. Ele ele fica aqui, né, nesse miolinho.

**Gustavo Bertolino:** Uhum.

**Renan Santos:** Mas em teoria não precisaria, né? Se eu já passei pelas steps aqui de de coleta de boleto, caso edite a oferta, eu Ah, entendi. Eu tenho que verificar IQ de novo, porque o IQ vai me dizer se vai paraa liberação ou não, né?

**Gustavo Bertolino:** É porque a gente vai antecipar,

**Raul Sobota:** É que se for a PR. Yeah.

**Gustavo Bertolino:** a gente vai antecipar toda essa validação de Q ali para antes da revisão, né? Eu falo o step mesmo, o step vai passar a morar ali, não? Então, se tiver uma edição de proposta, vai cair para pra etapa de formalização de novo. Aí o step seguinte vai ser o step de validação de quê?

**Renan Santos:** Beleza. Então, acho que para ficar registrado aqui funciona.

  
  

### **00:06:00**

  

**Renan Santos:** Acho OK passar de novo pela tarefa comercial e para solicitar aqui passar pelo fluxo todo de novo aqui. Eh, só que a gente vai ter um problema, né, hoje hoje sem esse fluxo de Q, quando a gente edita, quando a gente edita, volta aqui pra análise de formalização. Quando concluir a análise de formalização, a gente vai direto pra assinatura, certo? que até tá aqui, ó,

**Gustavo Bertolino:** É,

**Renan Santos:** análise aprovada,

**Gustavo Bertolino:** é no M.

**Raul Sobota:** É se aprovado. Sim.

**Renan Santos:** só que com IQ eu não posso ir direto. Ah, eu posso ir direto paraa assinatura assim porque calibração depois, né? O o meu único receio aqui é garantir que o sistema vai saber mesmo com caso de edição que é um IQ e que tem que passar para liberação, tá? Acho que é só eh reforçar aqui que a gente tem que ter essa esse teste ali. Beleza? Mas funciona, tá? Dá para seguir, mesmo que tenha essa essa coleta aqui inicial, se rolar uma edição de proposta na área de formalização, poderia ir direto paraa assinatura, sem problema.

  
  

### **00:07:03**

  

**Renan Santos:** Só que se for direto paraa assinatura, ele tem que verificar de novo para saber se é que para colocar liberação, tá? Mas essa tarefa do comercial, ela não é necessária. Eu não preciso passar por ela de novo em caso de edição de proposta, que não seria necessário.

**Gustavo Bertolino:** Mm.

**Renan Santos:** Eh, se for muito complexo fazer isso e a gente tiver que passar por aqui, não tem problema. a gente alinha com o comercial que se já tiver um boleto cadastrado, tiver na validade ainda, ele só confirma, não precisa falar com o cliente nem nada, confirma e segue. Só que o meu receio que vai cair pra revisão de novo no cliente. E é uma coisa que a gente não queria lá na outra no outro fluxo, né, de edição, que o cliente não visse a revisão de novo para não ficar em looping, ele editando várias vezes, né? Então eu iria por aqui, tá? Eh, vai direto para contrato e de contrato para liberação, sem passar de novo por atividade comercial. Só só teria atividade comercial de novo na casa no caso de refrutos, né, que é o que tá desenhado aqui, né?

  
  

### **00:07:57**

  

**Renan Santos:** Mas vou deixar o R falar primeiro.

**Raul Sobota:** Não era isso que eu ia falar, que ali são duas coisas, né? ali é meio que o refluxo de edição de proposta que daí tem nos dois e lá no finalzinho tem esse de liberação. se der algum problema no boleto, aí tem esse refluxo pedindo de novo e voltando pra pra revisão.

**Renan Santos:** Boa. Acho que seria legal aqui, Raul. E até o pessoal pode me corrigir se é isso mesmo que acontece lá no no temporal, tá? Mas na prática a gente não volta por uma etapa. A gente tem uma etapa igual nova. Talvez fique fique mais claro no desenho a gente colocar ela de novo. Não sei se fica mais claro, tá? Aqui fica fica muito mais claro assim porque eu sei que tá refazendo análise, né? Mas talvez facilite para entender que eu não vou passar de novo por isso aqui, tá?

**Gustavo Bertolino:** É, eu abro um step direto para um step diretamente paraa assinatura, vamos dizer assim.

**Renan Santos:** É tipo,

  
  

### **00:08:51**

  

**Raul Sobota:** Ah,

**Renan Santos:** a edição de proposta vem para uma nova caixinha de análise de formalização que pode voltar aqui,

**Raul Sobota:** tá.

**Renan Santos:** não tem problema, tipo, pode cair aqui e daí dessa caixinha a gente vai direto para cá, que é o que você fez aqui em cima,

**Raul Sobota:** Já vai direto.

**Renan Santos:** mas daí vai ficar bem mais claro, a não ser que você ah, acho que dá para deixar claro aqui com os pontinhos, tá?

**Raul Sobota:** Uhum.

**Renan Santos:** que é o voltar com com pontilhado e eu ir de novo com pontilhado. A gente sabe que é um uma parte ali,

**Raul Sobota:** Eu fiz isso na no de

**Renan Santos:** acho que já ajuda aqui.

**Raul Sobota:** divergência de valor lá, que daí eu não voltei para aquele primeiro de tarefa comercial da coleta do boleto. Eu criei um outro de coleta do boleto ali embaixo.

**Gustavo Bertolino:** Você duplicou, né?

**Renan Santos:** Aqui, né?

**Gustavo Bertolino:** Oh.

**Raul Sobota:** Exato. Em vez de voltar lá, eu fiz meio que um outro ali, ó,

**Renan Santos:** Isso.

**Raul Sobota:** chamado refluxo.

**Renan Santos:** Boa.

  
  

### **00:09:34**

  

**Renan Santos:** Perfeito. Refluxo. Coleta de roleta. E aqui tá. E aqui tá certo mesmo, porque a gente aqui literalmente a gente não volta porque é uma tarefa nova lá. Só que a step é a mesma esquema. A step, por mais que seja a mesma step, no fim ela é uma é uma step nova. E essa step nova, ela não é que que eu quero dizer que ela não volta. Ela não vai necessariamente voltar e refazer tudo que ela normalmente faria. A gente cria uma step nova daquela, só que a gente mapeia o que ela faz a partir dali. ela pode fazer uma uma ação diferente, sabe? Então é isso que muda assim. Então, mas assim, dá para dá para entender aqui, o time consegue entender mais para ajudaria no desenho, mas já tá bom para caramba aqui. Então, só pegando o final, eh, proposta confirmada, assinatura do contrato com valor correto, liberação. Vai, liberação, acreditas, quita financiamento. Aqui, na verdade, cara, só para ficar mais correto, eh, o quito financiamento também aqui, tá?

  
  

### **00:10:31**

  

**Renan Santos:** A liberação vai só validar o boleto. Liberação ainda é formalização nossa, não é BSP. Quando daqui em diante que vai para BSP, daí lá todo o processo de quitar boleto e fazer o pagamento embolso, tá?

**Raul Sobota:** Como que eu posso colocar aqui então? Creditas, valida.

**Renan Santos:** Valida boleto de quê?

**Gustavo Bertolino:** M.

**Renan Santos:** Aí se pegar alguma divergência e aí aqui divergência tem várias, tá? Pode ser o prazo, pode ser o valor, foi cadastrado errado. Algumas al eles podem editar aqui também, tá? Então eu deixarei genérico divergência, só que que eles não podem resolver, mas eles conseguem editar, se for algum erro de, sei lá, a pessoa digitou o valor errado, mas o eh o boleto é válido, eles conseguem atualizar o a validação mesmo que a do boleto para ver se não é fraude, para ver se não tá vencido. Acho que esses são, é principalmente isso. A divergência no boleto, sim. Refluxo comercial pede boleto autorizado. Valor mudou? Valor mudou? Não. Valor mudou sim.

  
  

### **00:11:33**

  

**Renan Santos:** Ah, boa. Se mudar o valor, volta paraa revisão. Isso aqui não tinha não tinha imaginado, tá? Tô pensando se é necessário aqui.

**Raul Sobota:** É, eu coloquei como, mas eu não sei se é um case real assim, se isso poderia acontecer, sabe? Tipo, atualizou o boleto, ficou menos ou mais, não sei se teria como.

**Renan Santos:** Pode ter.

**Gustavo Bertolino:** pode comprometer ali, né? Tipo,

**Raul Sobota:** Acho que é menos, né,

**Gustavo Bertolino:** tá Ou

**Raul Sobota:** na verdade. Verdade é menos, né? Porque, por exemplo,

**Renan Santos:** Vai ser vênus.

**Raul Sobota:** porque se a pessoa foi lá e pagou mais uma parcela,

**Renan Santos:** Exato.

**Raul Sobota:** daí ficou é juros,

**Renan Santos:** Deveria aumentar. Talvez juro. Tipo, sei lá,

**Gustavo Bertolino:** é,

**Renan Santos:** atrasou,

**Gustavo Bertolino:** se ela se ela atrasou,

**Raul Sobota:** né?

**Renan Santos:** por É,

**Gustavo Bertolino:** pode aumentar um pouquinho a ponto de comprometer o o valor máximo,

**Raul Sobota:** P juros é.

**Gustavo Bertolino:** né?

**Renan Santos:** mas acho que não é um case pra gente tratar agora, cara.

  
  

### **00:12:15**

  

**Renan Santos:** Acho que é válido pensar nele, mas eu esperaria o problema acontecer.

**Gustavo Bertolino:** Hum. É.

**Renan Santos:** Ele talvez aconteça no quando a gente tiver o prazo maior,

**Gustavo Bertolino:** Ah.

**Renan Santos:** tá? Hoje com 7 dias é muito pouco provável dele mandar um boleto com valor atualizado. Quando for 30 dias, se a pessoa se enrolar muito, pode acontecer, né? Isso considerando que normalmente é mensal, né? Essa incidência de juro, pagamento de Mas eu colocaria como opcional, nem opcional, cara. Até tiraria, na verdade, para não confundir, tá? senão alguma Iá pega o desenho aqui e acha que tem que gerar teste.

**Raul Sobota:** Se quiser podemos arrancar. Então nem tem essa daqui.

**Renan Santos:** Eu é

**Raul Sobota:** A gente sempre depois de o comercial pede boleto atualizado, já volta pra liberação para validar novamente o boleto, né?

**Renan Santos:** isso.

**Raul Sobota:** Tá, vou tirar aqui então.

**Gustavo Bertolino:** E ele pode pedir de pro comercial de novo, pode pedir, né, um boleto novo, né?

**Renan Santos:** Pode pedir o comercial vai pedir pro cliente boleto novo. Esse é o processo aí.

  
  

### **00:13:10**

  

**Gustavo Bertolino:** Isso direto

**Renan Santos:** aqui pode ir direto, é, pode ir direto do pra liberação,

**Gustavo Bertolino:** paraa liberação.

**Renan Santos:** né?

**Gustavo Bertolino:** Não.

**Renan Santos:** Nesse caso divergência, divergência de valor, talvez o próprio comercial alinha com o cliente ali, tipo, ó, para aumentar um pouco, o valor que vai cair é esse, tipo, eh, e sei lá, talvez no futuro o próprio comercial editar, sabe, essa oferta ali ou ai no futuro, né,

**Raul Sobota:** Uhum.

**Renan Santos:** para não precisar o cliente revisar de novo e refazer tudo.

**Raul Sobota:** Sim.

**Renan Santos:** Só que essa edição ainda é ruim aqui de qualquer forma, porque pela nossa regra, se editar valor depois dessa etapa, teria que voltar lá pro pra formalização. Aí seria o processo que você desenhou mesmo, teria que voltar para cá. Se aqui der edição de proposta, faria o fluxo de novo. Então um pouquinho mais complexo para agora. Aí fechou, tá? Eh, alguma dúvida sobre esse processo?

**Mateus Alcova:** Ah, eu tenho Renanbem rápido. Ah, fala aí, Go. A minha é bem besta.

**Gustavo Bertolino:** Não,

  
  

### **00:14:09**

  

**Mateus Alcova:** Pode falar.

**Gustavo Bertolino:** a a validação de Q ali envolve validar o IK e quitar o boleto, né?

**Renan Santos:** Não, validação é validação, que quem quita o boleto é BSP. É lá na etapa de desembolso,

**Gustavo Bertolino:** Ah, ok,

**Renan Santos:** né?

**Gustavo Bertolino:** ok, entendi.

**Raul Sobota:** aqui antes desse dinheiro liberado, então teria que ter uma caixinha que quitação do boleto, não é isso?

**Renan Santos:** Não necessariamente, porque para nós é uma etapa só mesmo, pensando em etapa, é uma só.

**Gustavo Bertolino:** É,

**Raul Sobota:** Угуm.

**Renan Santos:** BSP faz tudo lá dentro de uma de uma única etapa, né?

**Gustavo Bertolino:** existe, mas não é do nosso domínio. Raul, pra gente é desembolso. E aí eles se tiverem que fazer a quitação lá é por trás dos panos, mas é digamos de outro contexto.

**Renan Santos:** Isso. Eh, isso é um ponto, cara, que eu eu não sei se outros produtos é a mesma coisa, tá? Eu eu não sei se é home assim, Raul, e talvez por isso que você trouxe aqui, porque alguém falou de algum produto que o pagamento é feito pela formalização da BU mesmo.

  
  

### **00:15:07**

  

**Renan Santos:** Acho que é home porque home BSP lá, né? Ou é ou não é?

**Raul Sobota:** Eh, e eu não lembro muito bem desse desse final da da esteira lá, mas ele é diferente de de alto, com certeza.

**Renan Santos:** É,

**Raul Sobota:** Ontem a gente tava discutindo.

**Renan Santos:** eu lembro de alguém falar alguma coisa assim,

**Raul Sobota:** Uhum.

**Renan Santos:** pô. Mas enfim, por enquanto esse fluxo seria só de validação, tá? Eh, putz, ele é muito específico aqui de de auto, então é difícil de imaginar um cross produto aqui, tá? Para outros. Mate, você tinha uma dúvida também.

**Mateus Alcova:** Boa dúvida bem besta. É, no comecinho da da esteira ali tem o formalização, análise de formalização. Isso. Como que ela vai confirmar o IQ? É com aquela do lead, aquela marcaçãozinha lá,

**Gustavo Bertolino:** Não.

**Renan Santos:** Aqui é da duas formas aqui,

**Gustavo Bertolino:** Ja.

**Mateus Alcova:** não, né?

**Renan Santos:** cara.

**Mateus Alcova:** Tá.

**Renan Santos:** Você tem o automático que a própria política confirma.

**Mateus Alcova:** Ah, própria política. Ah, legal,

  
  

### **00:15:58**

  

**Renan Santos:** A política é a política vai a política vai verificar se tem gravando ativo e

**Mateus Alcova:** entendi.

**Renan Santos:** se o cliente informou IQ. Se o cliente informar IQ e tem gravame ativo, aí já é true direto da política, nem passa por análise humana. Se tiver alguma divergência,

**Mateus Alcova:** Entendi.

**Gustavo Bertolino:** Ja.

**Renan Santos:** ou um não fez, ou um cliente mandou IQ e não tem gravame, ou tem gravam e o cliente não mandou IT, aí tem análise manual de formalização. A gente suprimiu aqui, mas isso já funciona hoje. Não,

**Mateus Alcova:** Uhum.

**Renan Santos:** não precisa ter o detalhamento, mas vai cair pra análise manual. Análise manual vai pedir pro comercial confirmar com cliente se tem IQ. Cliente confirmou que a IQ ou cliente resolveu a pendência para não ser IQ. Eles atualizam e seguem o processo. Aqui

**Mateus Alcova:** Perfeito, cara. Beleza.

**Gustavo Bertolino:** Mas agora também vai ter o step de validação de Q nesse momento aqui, né?

**Renan Santos:** vai ter step de validação. Não tem validação de que nessa nessa etapa ou a gente não pede o boleto ainda nessa etapa

  
  

### **00:16:57**

  

**Gustavo Bertolino:** Não,

**Renan Santos:** aqui?

**Gustavo Bertolino:** mas no card seguinte é coleta de boleto.

**Renan Santos:** Ah,

**Gustavo Bertolino:** Não.

**Renan Santos:** sim. Quando for aprovado, aí a gente vai pra coleta. Mas daí coleta não tem validação ainda. Validação vai ser só lá com a liberação depois. Aqui é só coleta, pegar o o arquivo e cadastrar os dados do boleto ali.

**Gustavo Bertolino:** Então,

**Renan Santos:** Valor.

**Gustavo Bertolino:** mas a gente tem um step de IQ justamente para identificar se o leite tem IQ ou não a partir do que o motor decidiu e o que veio lá do cliente,

**Renan Santos:** Ah, sim, sim. Tá. É,

**Gustavo Bertolino:** entendeu?

**Renan Santos:** mas aí beleza. Eh, tá suprimido aqui também, mas ele existe.

**Gustavo Bertolino:** Tá?

**Renan Santos:** É que pro fluxo,

**Gustavo Bertolino:** É só para só para deixar claro que tem também esse step que é justamente que a gente

**Renan Santos:** pô.

**Mateus Alcova:** Ah, tá

**Renan Santos:** Вот.

**Gustavo Bertolino:** vai pegar ele e colocar nessa parte também.

**Vinicius Rodrigues:** Eu ia perguntar sobre isso,

**Mateus Alcova:** fechado.

  
  

### **00:17:37**

  

**Mateus Alcova:** M.

**Vinicius Rodrigues:** essa e essa step que vai aparecer logo antes do contato comercial procrador entender se deriva ou não para comercial.

**Renan Santos:** Что?

**Vinicius Rodrigues:** Desculpa, comecei a comecei a fazer a pergunta errada. Eh, hoje a gente tem o tem a gente tem essa Step depois da assinatura, porque a Step identifica se o cliente é isento ou não de da análise de Q.

**Renan Santos:** Yeah.

**Vinicius Rodrigues:** Se ele não for isento, a gente deriva para para comercial, né? O que vocês vão fazer agora é só mudar para derivar para para liberação, mas a step vai se manter, tá bem?

**Renan Santos:** Step vai manter lá para col.

**Vinicius Rodrigues:** Então vai, então a gente vai então a gente vai ter essa step nos dois lugares, né?

**Gustavo Bertolino:** É, entendi isso.

**Vinicius Rodrigues:** Ah, perfeito, entendi.

**Renan Santos:** É porque a gente tem que ver se tem q aqui antes de iniciar. E se não tivesse a sedição de proposta não precisava ver de novo. Eu só seguiria o fluxo até até o o final. Só que como tem edição de proposta, a não ser que eu faça uma edição de proposta, um workflow ali específico, Superclop falou, né?

  
  

### **00:18:36**

  

**Renan Santos:** Eu tenha um específico para quando tem Q e outro para quando não tenho. Eh, se eu fizer um para cada, não preciso ter uma segunda validação de Q. Eu já vou ter indo naquele caminho de não volta, né? Eu vou ter uma step comercial, eu vou ter aqui, vou verificar, ó, cliente, confirmei. Daí, dali pra frente, eu tenho workflow Q vai pegar comercial, vai ter a a revisão da proposta. Cliente, se o cliente não editar proposta, vai pra frente. Beleza? Se ele editar proposta, eu vou criar uma step análise de formalização que quando for concluída vai chegar aqui pr pra assinatura de assinatura. É, vai direto pra assinatura e da assinatura vai pra liberação sempre. Eu tenho, eu tô,

**Vinicius Rodrigues:** Eu

**Renan Santos:** eu tô dentro do superflow que já sabe que é IK e nunca vai deixar de ser IK ali. Eu não preciso fazer uma nova verificação. Se eu for fazer algo diferente disso nos workflows lá de esse miolo, opa, ia selecionar aqui, não, esse miolo aqui até a proposta tá dentro do subkfow, mas quando a proposta é editada eu saio desse subflow e volto pro principal.

  
  

### **00:19:37**

  

**Renan Santos:** Ah, eu preciso de uma nova validação lá de step. Acho que vai depender da modelagem ali de como que a gente vai seguir,

**Vinicius Rodrigues:** eu acredito que a modelagem é mais simples, é tratar como coisa coisas diferentes. Eh, então a gente

**Renan Santos:** uma vez que a IQ vai ter todo o direcionamento do Q até o final.

**Vinicius Rodrigues:** é não, tipo, a gente a gente ela lá no antes antes da assinatura identificou que a IK, ela step, manda para comercial, aí o orquestrador segue em frente. Lá na frente a gente repete o mesmo processo, mas a gente não vai usar subwork flows, não vamos usar nada,

**Renan Santos:** Tá.

**Vinicius Rodrigues:** é como se fossem, são pedaços diferentes, né? Então, acho que não vale a pena esse reaproveitamento porque causa eh muitos condicionais ali dentro do orquestrador. Então,

**Renan Santos:** Mas não vão não vão ter que ser duas steps diferentes nesse caso.

**Vinicius Rodrigues:** é é hum step para avaliar a invenção,

**Renan Santos:** É.

**Vinicius Rodrigues:** não é a mesma. Aí essa step, ela só existe porque é o orquestrador que precisa eh saber dessa informação lá do L. É,

  
  

### **00:20:35**

  

**Renan Santos:** Tá.

**Vinicius Rodrigues:** aí por isso que a gente criou uma step, mas é basic, é uma condicional simples. O campo tá preenchido com true. Se sim, faça isso. Mas como é orquestrador, a gente acabou criando um step para ele não ter que consultar dados da LAP, né?

**Renan Santos:** Entendi. É que na minha cabeça o que que o crestador vai fazer?

**Vinicius Rodrigues:** É.

**Renan Santos:** Ele vai pegar status completed da step,

**Vinicius Rodrigues:** Uhum.

**Renan Santos:** vai verificar se é linha. Aí ele vai tomar uma decisão, só que aqui ele tem duas decisões. diferentes para tomar, né? Se se eu rodar esse step aqui, a decisão dele é criar uma tarefa comercial. Se eu rodar essa step aqui,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** aqui, a decisão dele é criar de forma de liberação. Então ele tem que saber mais coisa, não só o link, ele tem que saber o que aconteceu antes, né?

**Vinicius Rodrigues:** Não,

**Renan Santos:** Ou no mínimo algum outro status para saber que que já passou de assatura,

**Vinicius Rodrigues:** ele ele não é.

  
  

### **00:21:17**

  

**Renan Santos:** alguma coisa assim.

**Vinicius Rodrigues:** É, então esse a magia ele não precisa olhar pro histórico, porque essa verificação que, por exemplo, eh, para avaliar se abre ou não tá fiberação já é num contexto pós- assinatura de contrato. Então, ele não precisa olhar para trás. O ele já ele e eh no no código a gente já sabe que é depois da assinatura,

**Renan Santos:** Ah, tá. Vai tá.

**Vinicius Rodrigues:** porque o código vem ele vem escrevendo, tipo, é uma história,

**Gustavo Bertolino:** é sequencial.

**Vinicius Rodrigues:** né? É sequencial

**Renan Santos:** Entendi. Boa. Fechou. Beleza. Acho que então teria nas duas aqui, né? com aqui teria uma verificação,

**Vinicius Rodrigues:** isso.

**Gustavo Bertolino:** Mas a Mas e quando,

**Renan Santos:** aqui teria uma segunda verificação.

**Gustavo Bertolino:** por exemplo, ele edita a proposta e volta paraa formalização, mas aí ele tem que ir direto pra assinatura. A gente consegue também is fazer isso sequencialmente,

**Vinicius Rodrigues:** Você dita a proposta?

**Gustavo Bertolino:** ó, eu vou editar a proposta e no que eu editei vai ter o refluxo lá paraa política de contrato na etapa de formalização.

  
  

### **00:22:11**

  

**Gustavo Bertolino:** Deu concluído, a gente quer que ele não passe pelo por essa por esse eh por esse por essa sequência de boleto e quer e etc.

**Vinicius Rodrigues:** Uhum.

**Gustavo Bertolino:** A gente quer que ele vá direto paraa assinatura.

**Vinicius Rodrigues:** Beleza. Vai, vai, vai, vai, vai, vai funcionar assim, porque a eh revisão de proposta é nessa caixinha aí que o Renan tá perto, né, em cima. Nesse momento, quando o orquestrador recebe o complit da revisão de proposta, ele só sabe olhar paraa frente. Então ele ele sabe que ele de duas uma, que quando ele ele passa pelo pelo pela revisão, ou ele vai abrir a tarefa ele ele vai abrir a tarefa de formalização e quando a tarefa de formalização for concluída, eh, ele vai ele vai derivar para contrato. Ele só conhece isso porque é é literalmente é porque não tem essa setinha de volta no fluxo,

**Gustavo Bertolino:** Entendi. É, é,

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** é estados finitos mesmo,

**Renan Santos:** Ah.

**Gustavo Bertolino:** né? Tipo,

**Vinicius Rodrigues:** Isso.

**Gustavo Bertolino:** é um, é um,

**Vinicius Rodrigues:** Eh,

  
  

### **00:23:04**

  

**Gustavo Bertolino:** é um, é uma programação de máquina de estado mesmo,

**Vinicius Rodrigues:** perfeito.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** O diagrama é sempre sequencial,

**Gustavo Bertolino:** verem.

**Vinicius Rodrigues:** né? Que a gente facilitou ali botando a setinha de volta, mas por orquestrador é sempre paraa frente. Ele ele não olha para trás.

**Renan Santos:** Boa. É aquilo que eu falei lá, Raul, de desenhar ele sempre o novo, uma caixinha nova e nunca voltar pra caixinha anterior, para ficar claro o que o orquestrador faz na prática, tá?

**Gustavo Bertolino:** Que é o que já é feito hoje,

**Renan Santos:** Eh,

**Gustavo Bertolino:** né, pro edição de proposta, né? uma vez que ele editou, rodou de novo a a política de contrato e etapa de formalização, uma vez que ele fez isso de novo, ele já vai para lá pro step de contrato, né? Ele não fica nesse nesse loop,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** é isso,

**Vinicius Rodrigues:** Não é,

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** não tem loop.

**Renan Santos:** é isso.

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** Exato.

**Gustavo Bertolino:** então já temos esse fluxo meio que validado.

  
  

### **00:23:47**

  

**Renan Santos:** Boa.

**Gustavo Bertolino:** Вот.

**Renan Santos:** Fechou. Então, olhando para as tesques ali, tá? A gente tem a tese do valor do saldo devedor. Eu criei separado, tá? Porque daria para puxar separado antes, só que agora que tá pronto o layout, dá fazero uma tesque só, tá? Talvez se eu acelite, mas vocês vem lá o que que é melhor. Mas acho que passar porque o o layout ele é mais importante para ir ali por causa disso aqui, que é o texto novo aqui, tá? Esse aqui o layout não faz muita diferença porque o código já tem isso, tá? Esse código foi importado da tela de oferta anterior. Então, se ele recebeu o valor lá que que ele deveria receber, ele já vai fazer o que ele tem que fazer aqui. Teoricamente teria que testar, mas ele já deveria fazer, tá? Eh, mas o que muda aqui então é hoje a gente não recebe o valor do LDFB, é a tesque um lá, tá? Eh, e a gente passaria a receber, pelo que a IA pegou ali, o BFF já tem um connect lá com, ah, não é o BFF, tá?

  
  

### **00:24:40**

  

**Renan Santos:** Daí tem que revisar talvez a história por causa disso. Ela pegou que o proposal já tem, já pega dados de aquisition,

**Gustavo Bertolino:** M.

**Renan Santos:** só que eu não tenho certeza se a gente deveria passar por proposal para buscar dados de acquisition para implementar a tela. Talvez sim, porque o proposal é para oferta, tá? Aí já facilita o caminho. Eh, mas seria isso. Propôle pegaria além dos outros dados que ele tá pegando, ele buscaria em que existe um valor lá do débito que a pessoa cadastrou, retornaria pro front. O front colocaria esse valor aqui nesses 3.000. Isso, esse valor é o que pega essa setinha preta aqui, tá? Ele vai avançar um pouquinho a setinha ali e o mínimo que a pessoa tem para pedir deixa de ser o mínimo 5.000. Passa a ser, não vou lembrar o que que passa a ser aqui, cara. Eu acho que ficaria o ainda os 5.000, mas pro saldo. Enfim, tem que entender como é que fica o saldo devedor, né? Mas o acho que acho que ele ele consegue deixar mínimo cinco, mas ficaria cair na conta dois.

  
  

### **00:25:32**

  

**Renan Santos:** uma coisa assim seria o o

**Raul Sobota:** É tipo isso. E você só arrasta até aquela pontinha verde ali.

**Renan Santos:** Isso. Então é isso que muda pro usuário fica mais claro que o valor que ele colocou lá de sal do devedor, por mais que esteja incorreto, não seja o valor exato, ele sabe que vai ser descontado. E o textinho adicional, esse aqui já não não tinha na tela antiga, esse é novo, é mais para deixar mais claro ainda, tá? Pra pessoa que tem que Ese aqui só tem que aparecer para quem tem Q, tá? O só quando a gente tiver um salto devedor que apareceria esse textinho. Se não tiver um salto devedor, não precisaria aparecer.

**Mateus Alcova:** Boa, Renan. Perfeito. Cara, eu separaria em tarefas diferentes porque, pô, e se o saldo devedor ele for maior com o que foi liberado pelo cliente, sabe? O que que a gente faz? Eu mandaria para erro, não sei, tipo um cenário assim, eh, não sei o que a gente pode fazer, Raul, também

  
  

### **00:26:21**

  

**Renan Santos:** Boa. Não, não acontece aqui porque essa tela, ela sempre joga no valor máximo. Eh, e assim, se o cara acabou de comprar o carro e tá pedindo aqui, vai dar maior, porque ele ainda tem 100% para pagar e aí a nossa LTV é 80%.

**Mateus Alcova:** sim,

**Renan Santos:** Aí pode acontecer, tá? E,

**Mateus Alcova:** exato.

**Renan Santos:** sinceramente, eu não faço ideia como que a tela se comporta, tá?

**Mateus Alcova:** Ah,

**Renan Santos:** Eu eu acho que ela acho que ela buga,

**Mateus Alcova:** cara.

**Renan Santos:** com certeza ela buga o o ele estraga. Eu nunca testei isso aí,

**Mateus Alcova:** Aham.

**Renan Santos:** cara. Mas vale o teste, tá? Compar que que vale o teste. Eh,

**Mateus Alcova:** Uhum.

**Renan Santos:** mas por que que você acha que tem que ser separado daí? Porque em teoria é só colocar esse texto a mais, tá?

**Mateus Alcova:** Não digo, eh, eu acho que eu entendi de e todas as alterações do Figma aí, até de revisão de proposta, ser uma tarefa só que você quiser, não é isso,

  
  

### **00:27:03**

  

**Renan Santos:** Ah, não, não,

**Mateus Alcova:** né?

**Renan Santos:** não, não.

**Mateus Alcova:** Ah,

**Renan Santos:** São só essas duas coisas aqui,

**Mateus Alcova:** maravilha. Ah,

**Renan Santos:** ó.

**Mateus Alcova:** maravilha. Então, mantenha a mesma tarefa assim,

**Renan Santos:** A,

**Mateus Alcova:** por favor.

**Renan Santos:** boa.

**Mateus Alcova:** Ah.

**Renan Santos:** As duas. É que eu escrevi duas histórias separadas. Eh, uma só para preencher esse saldo dor, outra só para incluir esse saldo aqui. E eu deixaria separado, mas daí você pede para ir aplicar junto, talvez. Sei lá. Vale, vale a pena servir.

**Raul Sobota:** Será que não não só será que não no leador ele já

**Renan Santos:** Desculpa.

**Raul Sobota:** não trava se a pessoa porque lá já tem o valor do carro, né? Nessa tela que a pessoa informa o IQ.

**Renan Santos:** Putz, eu não tenho certeza, cara. Eu vou tentar,

**Raul Sobota:** É,

**Renan Santos:** eu vou criar um lead que coloca o valor do veículo

**Raul Sobota:** não, só para desencargo de conseria

**Gustavo Bertolino:** Mas é tipo, veja,

**Mateus Alcova:** Como assim?

  
  

### **00:27:42**

  

**Gustavo Bertolino:** o valor máximo já tá impondo ao cliente colocar um valor máximo. Se ele coloca um valor de débito ali que extrapola esse valor, eu acho que a tela já vai entender, já vai entender que

**Mateus Alcova:** Não,

**Raul Sobota:** cair na pequena na real,

**Mateus Alcova:** G.

**Raul Sobota:** né?

**Mateus Alcova:** Não, não, não. É que o débito quando você informa numa tela cheia de campos, né? Você não tá indo num simulador ainda. Você tá uma etapa antes que você informa o valor e aí você só vai simular depois,

**Raul Sobota:** É.

**Mateus Alcova:** né? E esse é o problema, porque daí você pode colocar um valor muito alto e o cair na sua conta ali, o total não ser é então isso que a gente tá tentando evitar,

**Gustavo Bertolino:** vai ficar Negativo. Não,

**Mateus Alcova:** né? Tipo, colocar essa condição aí também,

**Raul Sobota:** Será que será que isso não é um critério paraa pessoa ser negada na PQ?

**Renan Santos:** deveria.

**Raul Sobota:** Porque depois depois que a pessoa inseriu isso que vai rodar as análises,

  
  

### **00:28:27**

  

**Gustavo Bertolino:** deveria, deveria por,

**Raul Sobota:** né?

**Mateus Alcova:** cara.

**Raul Sobota:** E daí ela vai chegar na tela de oferta.

**Mateus Alcova:** deveria.

**Gustavo Bertolino:** porque ela insere isso a primeira vez no leitador,

**Mateus Alcova:** Ah.

**Gustavo Bertolino:** que ainda não rodou a PQ, né?

**Raul Sobota:** isso.

**Renan Santos:** Mas é que é valor informado, né, cara? a pessoa pode ter digitado errado, congita errado ali, tipo, é difícil de de só que realmente se a gente usa essa informação, talvez alguma tela de erro ou sei lá, cair na na na de crédito, alguma coisa do tipo, fazer algum tipo de verificação mesmo, tá? Mas

**Vinicius Rodrigues:** Mas na na a gente tem insumos para rejeitar esse L na PQ, porque na PQ a gente não a A gente não tem o valor nem nem nem o valor do veículo,

**Renan Santos:** hoje não,

**Vinicius Rodrigues:** nem o valor máximo liberado.

**Renan Santos:** hoje é só o se tem Q ou não tem Q. A gente não manda o valor de pelo.

**Vinicius Rodrigues:** Ah, boa.

**Renan Santos:** Boa. Mas eu depois eu confirmo ali. É rápido fazer um quer dizer, era mais rápido fazer automático, né?

  
  

### **00:29:18**

  

**Renan Santos:** Mas enfim, tô fazendo na mão aqui. Assim, vou pegar exatamente o valor que eu tenho de valor do veículo para quanto falta pagar.

**Gustavo Bertolino:** Mas assim, para simplificar, não vale fazer o que o Vini sugeriu ali do tipo, ó, se não se eh se tem um débito maior do que o valor ali eh máximo. Não tem oferta pro cliente, nem mostraria.

**Renan Santos:** É, eu não me preocuparia com isso agora, tá? deve ser emcomum. Eh, não, não deve ser muito comum de acontecer, tá? Não que não possa acontecer, mas não deve ser comum. A gente tá depois, cara. Espera o problema surgir depois. Acho que não. Não, não,

**Vinicius Rodrigues:** Oh.

**Renan Santos:** não colocaria como esculpo. aqui dessa entrega, tá? Até para agilizar aqui, é mais pra gente pegar a maior parte dos casos,

**Mateus Alcova:** É total boa.

**Renan Santos:** eh, enfim, vai ficar o disclaimer ali. E o, se der problema, a gente tem comunicação e a pode falar com o cliente e a pode ver que porque por causa do Q. Na prática, esse Q aqui ele é é até um problema que a gente até replicou agora do eu não sei se replicou, tá?

  
  

### **00:30:20**

  

**Renan Santos:** Mas é um problema que a gente já tem nessa antiga. A pring não olha para esse valor.

**Gustavo Bertolino:** M.

**Renan Santos:** A gente que tem que passar descontado. E aí a gente passa descontado na tela de oferta, chama uma calculadora no no backf, eu tenho que fazer lá descontar, tem que pegar o IQ lá também fazer. É sempre no front. Se a IA for fazer IA tem que buscar o dado e descontar mandar para pring. Eh, óbvio que a gente poderia centralizar tudo no proposal, por exemplo. A gente pode proposal sempre buscar quando tiver que tipo eh faria num só. Eh, mas justamente por ser esse informado do cliente não é uma boa, né? Porque daí a no backofice a pessoa poderia ter lá tipo uma informação melhor para passar pro cliente do que eu ter intello nesse cenário em que eu tô colocando Q, né? Porque aqui não tem não tem opção da pessoa tirar. Esse é o ponto. A pessoa não pode editar,

**Gustavo Bertolino:** M.

**Renan Santos:** corrigir se que para poder valer, para poder simular melhor.

  
  

### **00:31:06**

  

**Renan Santos:** Então e isso a gente não vai fazer agora também. A gente só tá replicando a experiência daquela antiga, tá? Então ela tem tem problemas lá também e a gente vai replicar os problemas que ela tem. Só tá trazendo essa adequação igual tá lá. Conseguimos olhar como se comporta na esteira. Sim, se eu for aprovado aqui, mas acho que eu não vou ser porque tá fechando os 2 minutos já. O que talvez já pode ser um sinal de que alguma análise ali pegou, talvez pegue esse valor, né? Acho pouco provável, mais provável que tenha algum problema ali na

**Mateus Alcova:** Ou a gente olha a média também que eles preencham, preenchem lá, Rena, não sei quant é possível olhar essas métricas aí.

**Renan Santos:** Acho que o pessoal tem lá, cara,

**Mateus Alcova:** Tem lá, né?

**Renan Santos:** analíticas.

**Mateus Alcova:** A Tati perguntou ontem, né? Não sei se a pessoa respondeu. Já é um parâmetro paraa gente se se teremos problema ou não, sabe?

**Renan Santos:** Boa, ó, mas só para o meu lead foi aprovado na PQ e foi aprovado na PAC que não existe mais.

  
  

### **00:32:02**

  

**Renan Santos:** Então ele só seguiu, ele tá na tapa de crédito que ele não foi aprovado mesmo. Então alguma hora acontece aqui, mas também dá para pegar, acho que é mais rápido até editar um cara, igual a gente tava fazendo lá, edita no MDO o valor do IQ da pessoa, coloca um valor maior. O MDO não deixa colocar maior, eu acho. Não sei se ele tem uma validação, mas enfim, coloca o mesmo valor, um valor próximo, porque a gente fez esse teste, né? Eu tentei colocar e te mandei os prints lá. Acho que a tela dá um bug mesmo,

**Mateus Alcova:** Sim, é verdade, né, cara?

**Renan Santos:** né? Acho que talvez a gente já tenha até ten os prints já. Enfim, eh, então essa tesque, essas duas primeiras tes que já estão na criada são isso. A gente teria que criar uma tesque para mudança de fluxo aqui, que acho que daí não envolve o layout, né, que é o fluxo que a gente tava discutindo. E também tem que criar tesques paraa parte de que esse content aqui?

  
  

### **00:32:50**

  

**Renan Santos:** Ah, aqueles eh notas lá, né?

**Raul Sobota:** anotações para,

**Mateus Alcova:** Ne anotation Ah.

**Raul Sobota:** né?

**Renan Santos:** É que ele ficou em cima do outro layout aqui e não deixa mover.

**Raul Sobota:** Ah, pois é,

**Gustavo Bertolino:** É que aí muda, aí muda mais os disclaimers,

**Raul Sobota:** ele fica isso.

**Gustavo Bertolino:** né, Raul?

**Raul Sobota:** Vamos lá. Eh, acho que vou pelo primeiro mais simples, que é igual para todos, que é esse do total a receber,

**Renan Santos:** aqui.

**Raul Sobota:** que daí a gente cita também o financiamento, porque ele é genérico, né? Então, o valor líquido entra na sua conta com desconto de financiamento e débitos quando houver. Isso aí deixa padrão para todos.

**Gustavo Bertolino:** Mhm.

**Raul Sobota:** Aí os que são personalizados assim, né? É a mudança desse daqui. Então a gente não perde aquilo que já foi desenvolvido, que é esse dentro dessa desse cardzinho do veículo, né? A gente já tinha lá o financiamento ativo quando houver, que é o status bed, e a gente tem o alert ali. Daí muda o copy desse alert.

  
  

### **00:33:43**

  

**Renan Santos:** Eu vou eu vou te seguir aqui. mais fácil você mostrar ali,

**Raul Sobota:** Ah, boa. Não,

**Renan Santos:** porque senão senão não sei de qual que você tá falando exatamente,

**Raul Sobota:** tranquilo. É isso aqui, ó.

**Mateus Alcova:** M.

**Raul Sobota:** Então,

**Renan Santos:** pô.

**Raul Sobota:** esse aqui é o que eu tinha comentado, né? Ele muda o texto para todos, então não é nada personalizado. Esse aqui o que eu comentei que a gente não perde isso que a gente desenvolveu, que é esse status bed e esse alert aqui. A gente mantém mesmo se ficando lá embaixo. Acho que é legal a gente ter esse faz sentido no contexto do veículo aqui. O que muda é esse COP. E daí vamos ver aqui, né, se é possível a gente fazer essa personalização,

**Renan Santos:** Оп.

**Raul Sobota:** porque nesse caso aqui de que débitos, eu acho que faz sentido a gente falar, então vamos quitar os débitos e o financiamento com parte do seu crédito, né, só para reforçar essa ideia. E nos casos de só IQ, a gente fala só do financiamento.

  
  

### **00:34:34**

  

**Raul Sobota:** Então vamos quitar o financiamento com parte do seu crédito e o resto cai na sua conta. Quando for só débitos, a gente não mostra nada, porque a gente não tem esse contexto ali no no veículo. Então, teria essa se a gente consegue, né, pegar essa essa característica ali do lead e personalizar aqui eh desse aqui. Beleza, gente? Daí eu passo pelos outros aí.

**Renan Santos:** É só alteração de texto nos dois, né? A princípio.

**Raul Sobota:** Isso. Alteração de texto.

**Renan Santos:** Fechou?

**Raul Sobota:** E aqui, eh, dá esse aqui também. Acho que primeiro a gente quando tiver financiamento a gente começar a trazer aqui para dentro dos débitos. Daí acho que até isso aqui foi uma discussão ontem, né? Se ele entraria, se a gente se seria um abaixo desse daqui ou se ele a gente conseguiria categorizar ele assim como um uma coisa diferente do dos débitos vencidos. Pode falar.

**Renan Santos:** Eh, cara, é mais do ponto semântica mesmo, tá?

**Raul Sobota:** Uhum.

**Renan Santos:** Eh, em teoria o não seria o boleto de quitação, né?

  
  

### **00:35:40**

  

**Renan Santos:** O o que a pessoa tá pagando, né? Seria o, não sei, a gente usou só devedor, outros nomes lá, mas dá dá para seguir assim,

**Raul Sobota:** Hum. Pode ser.

**Renan Santos:** porque nos outros tem tipo o nome da do que foi mesmo, né? É que f\*\*\* porque ali virou título. Eu sugeri financiamento, mas financiamento é o título já, né?

**Raul Sobota:** É, pois é. Foi isso. Assim, só para não ficar redundante. Financiamento. Financiamento que ali igual olhar,

**Renan Santos:** Mas a gente tá usando, a gente tá usando boleto deitação nos outros cops também

**Raul Sobota:** tá? Deixa eu ver lá na oferta.

**Renan Santos:** pro cliente aqui ou lá na oferta, porque se for o mesmo termo.

**Raul Sobota:** Assim, na oferta a gente fala, ó, atualizamos o valor quando você enviar o boleto de quitação.

**Renan Santos:** Bo, acho que funciona. Então, cara, é bom que ele associa, não precisa ser tão semântico ali que tá certo.

**Raul Sobota:** É, ou saldo devedor. Beleza?

**Renan Santos:** Fechou?

**Raul Sobota:** Mas é isso, assim, acho que então o primeiro ponto a gente eh começar a consumir esse dado, né, que a gente vai ter ali, né, porque lá na etapa anterior o time vai inserir lá no no portal.

  
  

### **00:36:38**

  

**Raul Sobota:** E aqui aqui daí acho que já mora também uma complexidade aí de a gente precisa mudar esse texto, né, do valor a que tá, só que a ideia é ele ser personalizado, ele não ser aquele genérico assim quando houver. Então, por exemplo, nesse daqui que é IK débitos, a gente fala seu veículo tem um financiamento, então a gente afirma, né, tem o financiamento ativo e os débitos vencidos, vai quitar tal, tal, tal. Eh, quando é só IQ, a gente só fala disso. Então, se eu veio tem um financiamento, vamos quitá-lo. E o de débito é o de débito, né, normal, só mudança de de COP mesmo,

**Renan Santos:** E quando não tiver nenhum aí não tem o info,

**Raul Sobota:** de aproveit para atualizar is não aparece.

**Renan Santos:** né? Não tem modal. Beleza,

**Raul Sobota:** Exato.

**Renan Santos:** fechou.

**Raul Sobota:** Então é isso, assim, acho que é esse esse caso. uma mudança de cópia e essa personalização de dependendo do perfil aí.

**Renan Santos:** Boa. Aí vocês me dizem se vale a pena ser uma tesque só ou se dá o layout para dá para usar o handof aqui, né?

  
  

### **00:37:39**

  

**Renan Santos:** Randof lá de design,

**Mateus Alcova:** Eh,

**Renan Santos:** será? Ou não compensa.

**Mateus Alcova:** sim, eu acho que dá sim, cara. Eh, nessa parte do do texto você diz, né?

**Renan Santos:** É.

**Mateus Alcova:** E eu acho que vai precisar de layout paraa questão do texto e a separação em categorias ali. Só isso, bem rápido, dá para usar isso, mas o restante é mais texto mesmo. Então,

**Renan Santos:** É boa parte é texto.

**Mateus Alcova:** eh, cara, eu vejo aí eu separaria eh BFF front em uma tarefa e backend em outra, sabe?

**Renan Santos:** Mas o que que muda de backend aqui?

**Mateus Alcova:** Eh,

**Gustavo Bertolino:** Acho de backend não tem, não tem nada.

**Mateus Alcova:** não,

**Gustavo Bertolino:** Porque assim,

**Mateus Alcova:** né? É mais BFF, né?

**Gustavo Bertolino:** ele é porque inclusive no na camada do frontf ele também já conhece a questão ali do conhece a questão do da alienação ali do do IK

**Renan Santos:** tipo de vida aí,

**Gustavo Bertolino:** externo, mas ele não conhece o valor, então teria que teria que adicionar, fazer o BFF passar a conhecer também o valor do IQ, né?

  
  

### **00:38:34**

  

**Renan Santos:** ó. Ele conhece porque ele vai receber já na lista de débitos,

**Mateus Alcova:** de débits.

**Renan Santos:** né?

**Mateus Alcova:** É verdade,

**Gustavo Bertolino:** Ah, tá certo.

**Mateus Alcova:** eu viajei.

**Gustavo Bertolino:** É, tá certo.

**Mateus Alcova:** Era essa o ponto.

**Gustavo Bertolino:** É, é isso mesmo.

**Renan Santos:** É.

**Gustavo Bertolino:** É,

**Mateus Alcova:** Não é uma tesque só.

**Gustavo Bertolino:** pela lista, pela lista de débitos ele já sabe. Então, então não precisaria fazer mais nada no, no que tange ali a fronte BFF.

**Renan Santos:** Boa. O que é só copy? É, OK. Aí eu fico na dúvida, ma, se é melhor copiar o texto, colar na história? Eh, ou usar o layout, né, tipo Figma e tal para ir a eh porque

**Mateus Alcova:** Ah, bom ponto, cara. Eh, talvez é melhor usar o Figma para ela saber que é que é o a parte azulzinha que ela precisa colocar o

**Renan Santos:** fica mesmo

**Mateus Alcova:** texto, tipo isso, entendeu?

**Renan Santos:** boa.

**Mateus Alcova:** eh trocar o texto dinâmico,

**Renan Santos:** É.

**Mateus Alcova:** né?

**Renan Santos:** E aí a Iá consegue ler a o pelo Figma lá, ela consegue pegar esses esses comentários aqui, né, de contexto

  
  

### **00:39:21**

  

**Mateus Alcova:** Só que eu tenho que passar exatamente o, como posso falar ali? O, essa sessão branca aí, eu não sei como fala isso dentro do Figma,

**Raul Sobota:** o o frame.

**Mateus Alcova:** o frame.

**Raul Sobota:** Uhum.

**Mateus Alcova:** Obrigado. Esse wrapper aí,

**Raul Sobota:** Tá boa.

**Mateus Alcova:** ó,

**Renan Santos:** com print você passa.

**Mateus Alcova:** não com link mesmo. Clica para você ver. Ele gera uma URL lá em cima específica.

**Renan Santos:** Ah, entendi.

**Mateus Alcova:** E aí a gente passa o link desse nó, entendeu? Aí ele já sabe que tem uma anotation, entendeu? Eh,

**Renan Santos:** Tá.

**Mateus Alcova:** então tem que ir descrevendo várias.

**Raul Sobota:** E ô Mat,

**Mateus Alcova:** Oi,

**Raul Sobota:** nessa anotation que tem que especificar, por exemplo, naquele ali, eh, esse COP é só para casos de IQ mais débitos, o outro é só para casos de IQ ou não? Isso é em outro lugar que você coloca essa regra assim.

**Mateus Alcova:** cara, poderia ser também como anotation. Sim, a gente poderia. Ó, é que assim, agora a gente tem dois caminhos, né?

  
  

### **00:40:13**

  

**Mateus Alcova:** Eu acho que a melhor, como é coisa rápida que a gente precisa fazer, é mais a gente já trazer isso no escorpo da tarefa já refinada, entendeu? Então, e a ela vai ter toda essa diretriz no na parte do gira ali, né, na na tarefa, entendeu? Eh, deixa como está mesmo assim, R,

**Renan Santos:** É,

**Mateus Alcova:** que é o que

**Renan Santos:** é que aqui até dá para fazer, Gustavo, o de passar só o link do Figma, só que se você passar o link da tela inteira, a tendência irá talvez se perder em algumas coisas, né? tem informações que não são da tes e tal,

**Mateus Alcova:** Ah ja. M.

**Renan Santos:** não tá só para uma tes no outro caso lá.

**Raul Sobota:** É, eu não, só para registrar, gente, isso aqui é tipo a jornada mesmo, só pra gente discutir, daí eu tenho que quebrar o handoff disso daqui depois, beleza? Ah.

**Renan Santos:** Não,

**Gustavo Bertolino:** M.

**Renan Santos:** tranquilo. Ô, mas eu só sugeri só de, enfim, acho que não não precisa necessariamente ser naquele formato handof lá.

  
  

### **00:41:05**

  

**Renan Santos:** Acho que para ser mais rápido, copia, putz, talvez vha só copiar o texto e colar na história mesmo. E aí, ah, se localiza pelo título ali,

**Mateus Alcova:** Да.

**Renan Santos:** né? Tipo, ah, no total receber fez tal coisa. No onde tem os disclaimer de financiamento ativo, troca o texto para esse e vê se ela se encontra só com código.

**Mateus Alcova:** Ага.

**Renan Santos:** Acho que o que vai ser mais chato aqui é essa questão desse modal de volar equitar, mas não é tão mais chato, né? Porque você vai colocar ali, tipo, ó, se tiver IK débito, texto é esse. E você tem que explicar para ela o que que é IK débito, né? Porque tudo é débito. Então, se tiver financiamento mais qualquer outro débito, financiamento não é IQ lá, né? tiver IQ, mais qualquer outro débito, o texto é esse. Se tiver só qualquer débito que não tem Q é esse. Se não tiver nada, não tem os dois. É isso. Enfim, sorte acho que escrever ali.

  
  

### **00:41:50**

  

**Mateus Alcova:** Aha.

**Renan Santos:** Talvez isso tem que ser um pouquinho mais manual, né?

**Mateus Alcova:** Ja.

**Renan Santos:** Mas eu tentaria, cara, tentaria jogar esse enfigma para ela, falar para ela, tipo, pô, dá uma olhada só no que tá ali como ikidébito. do apenas em que pegar esse ah onde tá o bloco de revisão da proposta e ver o que que ela consegue gerar. Aí a gente vai editando.

**Mateus Alcova:** É, teria que passar um tipo um contêiner para ela aí. Eh, com um canvas,

**Renan Santos:** Vou gerar um um em volta dela aqui.

**Mateus Alcova:** é tipo um em volta, é para ela se guiar na na árvore, entendeu? É como se fosse um HTML, né, Ren?

**Renan Santos:** Uhum.

**Mateus Alcova:** Eh, aí eu não sei, cara. Ela vai, tipo, ela vai explorar tudo aí, né? Então, talvez ela se perca aí ela vai pegar ou tela de oferta, por exemplo, entendeu?

**Renan Santos:** Tá. É, talvez passar o link de cada um,

**Mateus Alcova:** Eh,

**Renan Santos:** então pega o link de cada um deles aqui. Mas dá muito trabalho, né?

  
  

### **00:42:36**

  

**Mateus Alcova:** não é bem rápido, cara. Acho que no refinamento dá para querer, quer dizer, na no escopo da tarefa que for fazer ali já dá para deixar bem claro isso.

**Renan Santos:** Boa. E aí, como é que vocês estão de tarefa? Como é que vocês acham que é melhor dividir? Eu dividiria alguém para olhar para esse aqui, porque essa história já é um escopo bem diferente das que tem layout. E alguém para olhar para as de layout.

**Mateus Alcova:** Hum.

**Renan Santos:** Separaria em dois aqui.

**Mateus Alcova:** Aham. Ah,

**Gustavo Bertolino:** Posso,

**Mateus Alcova:** eu posso olhar de Ah,

**Gustavo Bertolino:** eu posso posso pegar do orquestrador ali para modelar o fluxo novo

**Mateus Alcova:** que que você vai go Uhum.

**Gustavo Bertolino:** ali e aí o mate ficaria com a parte do fronte.

**Mateus Alcova:** É, eu já pego.

**Renan Santos:** É,

**Gustavo Bertolino:** Eu

**Mateus Alcova:** Uhum. Pode deixar.

**Renan Santos:** pode ser. Mas daí de novo, que que são de tesque eh em andamento para

**Mateus Alcova:** Ah,

**Renan Santos:** acabou de fazer a dele já especí?

  
  

### **00:43:23**

  

**Mateus Alcova:** tá tudo bem.

**Gustavo Bertolino:** tô livre. Eu eu tava com aquela tarefa de vistoria porque eu não tinha nenhuma outra.

**Renan Santos:** Fechou. Então é, já poderia seguir. E os teus lá, Mati era?

**Mateus Alcova:** O meu é só basicamente colocar o o botão do WhatsApp no header, né?

**Renan Santos:** Ah,

**Mateus Alcova:** E aí o É,

**Renan Santos:** esse é bom.

**Mateus Alcova:** já tá fazendo aqui, então tá, eu consigo colocar em paralelo essas daí também em paralelo.

**Renan Santos:** Boa. Fechou. É, essa aí é importante a divistoria ali. Acho que menos importante, tem que corrigir também, mas aí a Mari pode puxar depois que ela tá tocando esses de vistoria, né?

**Mateus Alcova:** Uhum.

**Renan Santos:** O esse da do da IAS que é importante a gente fechar ali porque a gente quer fomentar comunicação, então isso é legal focar nele mesmo. Quando finalizar acho que pode pegar aqui na sequência,

**Mateus Alcova:** Exato.

**Renan Santos:** tá?

**Mateus Alcova:** Tá bom. Beleza.

**Renan Santos:** Fechou? E aí lembrando, tipo, ó Alvini tá de sniper, né?

  
  

### **00:44:09**

  

**Renan Santos:** A gente tem que ter uma discussão sobre discussão, não, a gente vai seguir com o modelo de sniper porque até vi na na reto lá que tava era positivo, né? A gente tá trazendo como um bom ponto, só que a gente reduz uma pessoa do do ciclo de sniper, tá? Que que que acontece com isso? A gente vai ter em algum momento, a gente só vai ter três pessoas ciclando, eh ou a gente coloca o Marcelinho para ciclar e aí não acho que funciona. A gente já teve bastante discussão do STF participar também, tá? Normalmente não funciona bem. Eh, mas o que vai acontecer é que dentro de um mês sempre vai ter uma pessoa que vai rodar duas vezes a semana de sniper. Então, acho que é legal a gente ter aquela conversa sobre escopo do sniper. Sniper olhar só porque é coisa de sniper mesmo e não ficar puxando tesque do board mais, tá? A gente tava fazendo isso para aproveitar, mas acho que daqui para frente o ideal é não ter isso.

  
  

### **00:44:58**

  

**Renan Santos:** Tá. Então, eh, eu nem sei quem seria o próximo. Vini, você sabe depois de você ali, eu já não lembro quem que é analista.

**Mateus Alcova:** Ô Renan,

**Vinicius Rodrigues:** Eh, o

**Mateus Alcova:** mas ah, é, sou eu, sou eu, Renan. Mas cara, trazendo meu ponto de vista assim, eu acho da hora. Vocês não gostam, galera, de executar a tarefa e colocar coisas novas?

**Gustavo Bertolino:** É legal quando você descobre É legal quando você descobre o problema,

**Mateus Alcova:** A gente pode,

**Gustavo Bertolino:** mas até você descobrir, cara, você tá no Você tá deriva.

**Mateus Alcova:** é, é, não, eu digo esse ponto que o Renan trouxe assim, sabe, de só focar uma coisa de sniper, sniper mesmo.

**Renan Santos:** Isso é você acha que entendi que você acha que é melhor focar só em coisa de ziper do que ficar fazendo tesque ou você acha legal fazer tesque também?

**Mateus Alcova:** Eu eu acho legal fazer as tescas também,

**Renan Santos:** Ah, boa. É que o problema,

**Mateus Alcova:** tipo, você tá entregando uma melhoria,

**Gustavo Bertolino:** É,

**Renan Santos:** o o problema,

  
  

### **00:45:43**

  

**Mateus Alcova:** tipo,

**Gustavo Bertolino:** eu eu acho que não tem que ter foco.

**Mateus Alcova:** isso que eu queria dizer.

**Renan Santos:** o problema disso,

**Mateus Alcova:** Ah, então beleza,

**Renan Santos:** cara,

**Mateus Alcova:** então fechou.

**Renan Santos:** então,

**Gustavo Bertolino:** Ok.

**Renan Santos:** é que o problema disso,

**Mateus Alcova:** Beleza.

**Renan Santos:** ma, que a gente vê é que não você não consegue dar foco, cara, pra tesque. Aí,

**Mateus Alcova:** Não concordo.

**Renan Santos:** que que vai, que que vai acontecer?

**Mateus Alcova:** É.

**Renan Santos:** Se é uma tesquec importante, tende a você atrasar. Ela é ruim pra gente. Se não é uma tesca importante,

**Mateus Alcova:** Aham.

**Renan Santos:** beleza, tipo, é uma tesca de melhoria. Eh, você até consegue, mas você vai conseguir demorando mais, você vai ficar tirando teu foco de outras coisas. É mais pro direcionamento de foco, tipo, ao invés de estar olhando só para, pô, deixa eu olhar o snack, ver se tem algum alerta, ver se tem um gop, deixa eu ainda chegar uma melhoria, olhar uma melhoria que eu posso fazer, você tá olhando pro board para ver se a tua teste foi, se a rodou, você vai fazer um deploy, tem que ficar olhando se ela subiu certinho ou não.

  
  

### **00:46:27**

  

**Mateus Alcova:** Concordo,

**Renan Santos:** Esses vi esses vídeos de foco aqui acho que complica,

**Mateus Alcova:** cara.

**Renan Santos:** mas eu acho legal o Sniper puxar tesque técnica, tesque escrita,

**Mateus Alcova:** Isso.

**Renan Santos:** que não é dependência de produto, tesque pontual, tesque putz, tinha uma tesque lá de criar um dashboard, pô, cara, dá para puxar.

**Mateus Alcova:** Adicionar um log.

**Renan Santos:** Tinha uma tesque de acionar um log que a gente deixou anterior,

**Mateus Alcova:** Adicionar um log.

**Renan Santos:** cara, isso é muito tranquilo para fazer.

**Mateus Alcova:** Aham.

**Renan Santos:** É, acho legal nesses casos de tesquec que a gente débito técnico que a gente deixou mais simples assim, sabe? mais técnico mesmo. Acho que é interessante, só que daí ficaria aberto ao sniper. Pô, esse dia tá tranquilo, não tá acontecendo igual ontem lá que o Renato mandou que tinha pouco alerta, tava muito, tava um marasmo ali na no alerta. Pô, dia tá tranquilo,

**Mateus Alcova:** Graças a Deus.

**Renan Santos:** não tá tendo problema na operação. Eh, cara, dá para puxar uma testa assim. Aí fica até critério do sniper,

  
  

### **00:47:11**

  

**Mateus Alcova:** Вот.

**Renan Santos:** escolher qual teste que ele vai puxar, tipo, fica bem mais aberto aí. Mas enfim, era só esse disclaimer de que a gente agora tem tipo eh menos pessoas, a gente vai paralizar menos, tá? Então a gente vai ter um sniper rodando, dois devs na na esteira. Eu não vou ter dois temas rodando com os devs na esteira, sabe? Vamos tentar sempre ter um tema mais focado. Eh, então hoje ainda dá, né? Beleza, para temas menores, subir o botão de chat é um tema OK. Mas, por exemplo, garantidor, esses ajustes de Q, por exemplo, com outra demanda junto já não funciona. Eh, esse eh garantidor com aquela análise manual de crédito não funciona. A gente vai fazer sempre um por vez, tentar colocar, tipo, focar em uma demanda por vez, tá? Acho que essa que vai ser a mudança principal.

**Gustavo Bertolino:** Eu não

**Renan Santos:** Então, a gente vai paralisar menos do que hoje. que a gente paraleliza. Óbvio que vai ter uma coisa ou outra que vai ficar ali uma correção de vistoria, um débito e tal, mas demandas grandes a gente tem que tentar focar sempre todo mundo na mesma demanda.

  
  

### **00:48:07**

  

**Gustavo Bertolino:** É, e outro ponto também, Renan, eh, acho legal essa questão de ser sequencial, a gente focar em um único tema por semana ali para não perder o foco de iniciativas, mas também, por exemplo, a gente vai ter que ter um perfil aqui dentro do time cada vez mais eh mais eh vamos dizer assim, full stack, né? Porque vai ter semana que eu vou est no sniper, aí vai estar o ma e a Mari. Então ambos vão ter que trabalhar com coisas de back end ali às vezes, né? E é coisa às vezes só do back end,

**Mateus Alcova:** Sim,

**Gustavo Bertolino:** sabe?

**Mateus Alcova:** concordo.

**Gustavo Bertolino:** Então só para alinhar assim essa questão de no

**Renan Santos:** Boa. Perfeito. Inclusive eu eu na minha visão já é assim, tá? Na minha visão, somos todos.

**Gustavo Bertolino:** Sim. Sim.

**Renan Santos:** Eh,

**Mateus Alcova:** Uhum.

**Renan Santos:** óbvio que cada um com sua especialidade ali de V tá rindo do meu permanente ali. Ai, ô, tem que ter cliente, cara. Tem que chamar os clientes não pode dar problema.

  
  

### **00:49:03**

  

**Renan Santos:** Mas acho assim, cada um com seu stack, mas totalmente aberto para todo mundo puxar tesques eh de outros contextos, tá? A gente já tem feito isso, principalmente quando começou com o sniper, né? A gente tava muito dividido antes de ter a a semana de sniper de testes de fronte, porque a gente tinha muito isso de tesques de front, teste feedback. Com o tempo a gente não vai ter tanto, vai ter uma tesque que mistura as duas coisas, vai ter, é difícil começar a fazer essa divisão, né? Então é ideal a gente ter esse contexto e aí acho que o o Vini Gustavo ali mais contexto do front, né, de como ele funciona e tal, são menos sistemas, querendo ou não, hoje é mais fácil do que era na em alto lá, né, que tinha muito mais coisa. Eh, mas proc, principalmente MAR e Mate, conhecer mais os sistemas do BEC. Vocês participaram de todas as conversas, ouviram bastante, né, mas mexeram um pouco no código. Agora vocês estão mexendo mais ú esse último mês para cá, né, mexendo mais no código do back end.

  
  

### **00:49:53**

  

**Renan Santos:** E acho que tá super positivo, cara. Tá funcionando bem, é legal para todo mundo. Todo mundo ganha essa skill da outra da outra vertente ali, né, que te que te tinha menos.

**Mateus Alcova:** Ne. Mhm. Aha.

**Renan Santos:** E e a gente não fica com muita dependência. Putz, preciso do mate aqui porque é uma tesque do web lá, cara. Pô, não necessariamente. Óbvio que se ele tiver aqui é muito melhor perguntar para ele. Ele tem a referência melhor do que foi feito. Eh, assim como a gente faz o back, cara, tipo, sei lá, tinha uma demanda que o Gustavo e o Vini pegaram, que o Gustavo fez o começo de cartões lá, Gustavo fez o começo, o Vini fez o final. É que o V vai ter mais contexto da parte final porque ele que implementou, mas eh se ele não tiver aqui, o ideal é que todo mundo consiga buscar esse contexto, seja com IA, seja com outras pessoas, enfim, com documentação, que às vezes a gente falha um pouco em documentar em confluência, né, que enfim, mas eh de alguma forma a gente tem que conseguir esse contexto,

  
  

### **00:50:39**

  

**Gustavo Bertolino:** É,

**Renan Santos:** né?

**Gustavo Bertolino:** e o mesmo vale para para todas as lógicas de step ali que o Vini fez. E aí depois eu terminei e o contrário, né? A gente conseguiu dar a vazão sem sem ter percalços ali,

**Renan Santos:** Exato.

**Gustavo Bertolino:** né?

**Renan Santos:** É isso.

**Gustavo Bertolino:** Então acho que é o o é manter o a mesma cadência, sabe?

**Renan Santos:** né? A longo prazo a gente vai ser full stack e full sistemas aí innerce

**Mateus Alcova:** Não,

**Renan Santos:** vai ser padrão, cara. Você não vai price, preciso mexer alguma coisa, vou mexer lá. Não dá nem para falar de pring só vai.

**Mateus Alcova:** mas o stack também alinha é mais próximo de produto ainda mais, né?

**Renan Santos:** É.

**Mateus Alcova:** Também tem isso.

**Renan Santos:** E cada vez mais. Exatamente, cara. Isso é um ponto que vai.

**Mateus Alcova:** Doideira.

**Renan Santos:** A gente já começou a ter um pouco disso, né? E vai ter mais agora com os novos temas.

**Mateus Alcova:** Aham.

**Renan Santos:** É isso. Poo, Fustec Develops.

  
  

### **00:51:24**

  

**Renan Santos:** Develops a gente já já vinha fazendo já há algum tempo, né?

**Mateus Alcova:** Pode botar noinho. Verdade.

**Renan Santos:** Boa, galera,

**Mateus Alcova:** Boa.

**Renan Santos:** fechou. Eh, acho que então fica aqui para refinar. Se tiver alguma dúvida, manda ali. Se precisar de puxar alguma agenda de novo à tarde, a gente tenta achar um horário, tá? Eh, mas eh uma bem direcionada agora.

**Mateus Alcova:** Não.

**Gustavo Bertolino:** Ô,

**Mateus Alcova:** Bem.

**Gustavo Bertolino:** Renan, eh, pessoal, também é só para lembrar que eu vou ter a consulta lá para levar minha mulher hoje, tá? Então,

**Mateus Alcova:** Uhum.

**Gustavo Bertolino:** a partir do almoço, eu vou estar ausente. E aí, Renan, se puder remarcar lá o nosso one ano, porque eu acho que eu consigo chegar às 4,

**Mateus Alcova:** Так.

**Gustavo Bertolino:** mas pode ser que tenha um atraso ali, porque vai ser em outra cidade, ela vai fazer uma endoscopia, então pode ser que tenha algum algum atraso ali,

**Renan Santos:** Tá boa.

**Gustavo Bertolino:** tá? Só para avisar vocês,

**Renan Santos:** Eu vou remarejar aqui já.

**Gustavo Bertolino:** pessoal, eu vou estar ausente na parte da tarde ali, tá?

**Renan Santos:** Beleza. Já alterei aqui, Gustavo.

**Gustavo Bertolino:** Beleza?

**Renan Santos:** Deixei para cima. E aí, Dari? Qué valeu galera,

**Mateus Alcova:** Beleza.

**Renan Santos:** até a próxima.

**Mateus Alcova:** Valeu,

**Gustavo Bertolino:** Valeu,

**Mateus Alcova:** pessoal.

**Gustavo Bertolino:** pessoal.

**Mateus Alcova:** Até mais.

**Vinicius Rodrigues:** mais

  
  

### **A transcrição foi encerrada após 00:52:43**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
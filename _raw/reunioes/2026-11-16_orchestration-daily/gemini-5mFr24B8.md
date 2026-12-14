# **ð Observações**  

 nov. 16, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjExMTZUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?usp=drive_web&tab=t.2bphefidckq6) 

  
  

### **Resumo**

Reorganização de equipes com alinhamento de fluxos e validação de entregas.  
  
**Retorno ao Trust e Edições**  
Equipe retorna ao Trust e define fluxo inicial de edição no comercial.  
  
**Testes e Implementações em Produção**  
Testes de top-up finalizados com entregas de biometria enviadas para produção.  
  
**Foco em Discovery e Filtros**  
Estratégia direcionada para Discovery e validação de limites de crédito.

  
  

### **Decisões**

## **Alinhada**

  - **Atuação concentrada de Marcelinho em Discovery** O time alinhou que Marcelinho focará exclusivamente em atividades de Discovery para que os demais desenvolvedores realizem a codificação, implementação e testes.
  - **Filtragem simplificada para liberação de crédito** O time aprovou a criação de um passo intermediário que verifica a existência de oferta para encaminhar leads à mesa de crédito e destravar o fluxo.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Retornar para Trust: Realizar o retorno do suporte para a frente Trust a partir da próxima semana conforme solicitado.
  - \[Tatiana Nogueira\] Verificar comprovação de residência: Questionar a Bruna sobre a necessidade de comprovação de endereço para leads que realizaram edições de dados.
  - \[Vinicius Rodrigues\] Criar STEP de crédito: Implementar o STEP para o envio de solicitações à mesa de crédito para destravar leads com ofertas válidas.
  - \[Marcelo Rodrigues (Marcelinho)\] Focar em Discovery: Priorizar o trabalho de descoberta e refinamento de novas demandas técnicas para facilitar a implementação pelo restante da equipe.
  - \[O grupo\] Coordenar tarefas: Organizar o fluxo de trabalho para paralelizar as entregas de edição e evitar lentidão no progresso dos projetos.

  
  

### **Detalhes**

**Organização da Equipe e Retorno para o Trust**: Ronaldo Dias orienta Luiz Morais a retornar para o Trust na próxima semana, resgatando recursos caso a demanda aumente. Luiz Morais comenta que o restante da equipe retornará na mesma semana, reforçando o escopo de trabalho, e planeja concluir as demandas pendentes até o período ([00:00:00](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.7vl6lfdbffu)).

-----

**Fluxo de Edição de Dados de Residência e Integração com Holding**: Vinicius Rodrigues relata os resultados de uma Spike realizada para definir o fluxo de edição de dados de residência do solicitante, em alinhamento com as equipes de formalização e comercial. Vinicius Rodrigues aponta que a maioria das edições ocorre no comercial e raramente após a isenção ou aprovação da formalização, definindo que a entrega inicial focará no comercial. Além disso, a holding concordou em emitir eventos de erro e conclusão para o participante enviado na solicitação, facilitando o reaproveitamento da política de residência ([00:01:01](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.bjka1thi3ihn)).

-----

**Implementação da Tela de Edição de Dados Pessoais e Testes de Top-up**: Marcelo Rodrigues (Marcelinho) detalha a finalização dos testes de top-up para validar o impacto nas telas que atendem tanto top-up quanto varejo. Marcelo Rodrigues (Marcelinho) explica que o botão de edição genérico permite alterações pelo comercial até o início da análise de Know Your Customer, momento em que o bloqueio é aplicado ([00:02:04](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.wrgbqz6lhpeu)). Para a formalização, as edições exigem o reprocessamento e ajustes no orquestrador Papilona para permitir a reabertura do fluxo ([00:03:05](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.ui5of3rynf4f)).

-----

**Riscos na Edição de Endereço de Leads Top e Separação de Políticas**: Ronaldo Dias levanta um alerta sobre a necessidade de comprovação de residência caso um lead top edite o endereço, o que Tatiana Nogueira investigará junto a Bruna ([00:04:00](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.p7kq9lt2prfj)). Luiz Morais informa sobre uma Spike no Trust para separar as políticas de renda e residência, atualmente unificadas, permitindo rollouts graduais futuros por meio de flags e alterações de código ([00:04:48](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.ez0h31d6p3zi)).

-----

**Atualizações das Tarefas de Garantidor e Front-end por Mariana Munari**: Mariana Munari atualiza que concluiu as tarefas da tela do garantidor na sexta-feira, restando apenas o documento de identidade ([00:05:46](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.pd56qfrpyesa)). Mariana Munari realizou correções em pull requests anteriores e ajustes na exibição geral de documentos, estando disponível para direcionar o foco para o front-end de edição assim que receber orientações ([00:07:12](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.d66tiabn79u2)).

-----

**Implantações em Produção e Tarefas de Backoffice e Trust**: Luiz Morais lista as entregas realizadas para produção, incluindo a reutilização de biometria pendente do garantidor com checagem de validade no backoffice, a rota para gerar links de biometria do garantidor no Trust, e a liberação da edição de nome, telefone e e-mail do titular com travamento pós-análise de Know Your Customer ([00:07:12](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.d66tiabn79u2)). Luiz Morais também submeteu uma skill de Trust para code review e realiza testes na identificação de coleta de documento de identidade do garantidor ([00:10:08](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.sf87vu3b2szu)).

-----

**Otimização do Fluxo de Trabalho e Foco em Discovery**: Ronaldo Dias e a equipe discutem estratégias para paralelizar entregas e evitar lentidão operacional devido ao volume de tarefas simultâneas ([00:11:28](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.gakg4lkm5gji)). Marcelo Rodrigues (Marcelinho) sugere concentrar os esforços em Discovery para que o restante da equipe execute a implementação com base em premissas validadas, com o apoio de Tatiana Nogueira nas agendas ([00:12:49](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.9yjwbl84xrrt)). Adicionalmente, Vinicius Rodrigues pontua que correções de endereço em canais como B2B ou parceiros chegam frequentemente incompletas à formalização, reforçando a importância de antecipar validações no comercial ([00:14:34](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.5hmkdlp4kugw)).

-----

**Integração da Mesa de Crédito e Filtros de Limite CRT/CRBen**: Vinicius Rodrigues e Ronaldo Dias discutem a necessidade de alinhar a atualização de renda com a mesa de crédito recém-implantada ([00:16:40](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.g9e7yde1jsh4)). Vinicius Rodrigues propõe criar uma etapa intermediária para filtrar leads cujo limite do CRBen (CRT) esteja comprometido antes de enviá-los para análise manual, verificando a existência de ofertas ([00:19:20](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.xj7i2so10xxm)) ([00:22:59](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.n6bzn0igzvgu)). Marcelo Rodrigues (Marcelinho) relata conversas com Edu sobre restrições arquiteturais no motor de precificação, determinando que o filtro de limites deve ser executado pelo lado da aplicação, consolidando o consenso de implementar rapidamente essa validação para destravar a esteira ([00:20:16](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.c71e0emqftc4)) ([00:24:09](https://docs.google.com/document/d/1LdP8TULExk2_wVoJ3SsFYEd7X2DyKrqVv7n5mFr24B8/edit?ouid=108913238464406425154#heading=h.t6z35l64399t)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=nzfIwqe1kcxc5yjHJOd0DxIWOAIIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 16, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:00**

  

**Ronaldo Dias:** Ah, o sonho, né? O sonho de princesa,

**Tatiana Nogueira:** devagarinho.

**Marcelo Rodrigues (Marcelinho):** ia roubar,

**Ronaldo Dias:** né? A gente vai devagarinho,

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** daqui a pouco eu uso capião, né? A gente não devolve mais.

**Luiz Morais:** Capião é bom.

**Ronaldo Dias:** Mas Luiz, então, só pra gente se organizando, eh, paraa semana que vem você voltar para trust, tá? Mas espero não precisar, mas se a coisa apertar, a gente puxa de volta.

**Luiz Morais:** Pronto. A gente tava prevendo, já tava até conversando com o Marcelinho. A semana que vem também acho que já quando o pessoal volta, né?

**Ronaldo Dias:** Isso,

**Luiz Morais:** três voltas.

**Ronaldo Dias:** isso. Aí a gente já tá reforçado de novo.

**Luiz Morais:** Tava até planejando já tentar matar esses aqui aqui até a semana que vem, ó.

**Ronaldo Dias:** Boa. Então vamos pro board.

**Vinicius Rodrigues:** Boa. Bora lá. Eh, então, começando aqui por mim, eu na sexta eu dediquei mais tempo ali na Spike para gente decidir o fluxo de edição de dados de residência do solicitante.

  
  

### **00:01:01**

  

**Vinicius Rodrigues:** Então, fiz um desenho ali, levei eh conversei com o time de formalização, com time de comercial, a gente conseguiu simplificar bem. Eh, em síntese, a gente viu que a maior parte das edições acontecem eh ainda no comercial, tá? E geralmente não tem edição. É muito raro alguém querer editar o dado depois que ele que ele já foi isento ou ou a ou formalização já aprovou. Então isso simplifica bem aqui. Então a gente vai por esse caminho, é entrega um, depois a gente trata a a essa possibilidade de edição e formalização, mas o ganho mesmo é no comercial. Então, já conseguimos fechar bem o escopo. E acho que é isso. Tem tem essas que tem essa que tem um holding que depende do do 10. A gente conversou com eles também na foi na sexta ou na quinta, já até me esqueci. E eles eh decidiram que vão emitir no evento tanto de erro quanto de complited de quem qual foi o participante que a gente mandou na solicitação. Então eles concordaram por essa abordagem.

  
  

### **00:02:04**

  

**Vinicius Rodrigues:** Vai facilitar bem aqui a nossa vida de reaproveitar a polícia de residência. pros participantes aí de alto, tá? Acho que do meu lado é isso.

**Marcelo Rodrigues (Marcelinho):** Bom, deu para avançar com essa daí da edição de dados, né? A gente já tá pronto ali, já tava em corri de review, né, a parte da tela e aí estamos só eu tô só finalizando um teste eh da parte de top, porque essa tela vai impactar quando a gente ligar, vai ligar pros dois. Topup foril. Aí até pediu ajuda do time de NR lá, como é que eu gero um topup e tal.

**Vinicius Rodrigues:** Угуm.

**Marcelo Rodrigues (Marcelinho):** Aí o Felipe já me explicou aqui, eu tô gerando topup em stage para testar isso daí para validar se vai ter reabertura do youror customer, porque esse é o grande ponto, né? Se a formalização até dando um passo atrás, né? A gente já tá com em prod com a tela de edição pro comercial. Então, o comercial já consegue ir lá editar eh, e-mail e telefone, só que quando vai lá paraa frente,

  
  

### **00:03:05**

  

**Ronaldo Dias:** formalização, né?

**Marcelo Rodrigues (Marcelinho):** oi,

**Ronaldo Dias:** É,

**Marcelo Rodrigues (Marcelinho):** desculpa,

**Ronaldo Dias:** tá para formalização, não é só comercial,

**Marcelo Rodrigues (Marcelinho):** não, só comercial, só isso,

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** que que até que na verdade qualquer pessoa, na verdade, o botão editar genérico, sabe que vai até a etapa de no youror customer, começou a análise de customer, não pode editar mais e aí mesmo que tenha refluxo, não consegue mais editar. E aí a segunda parte que a gente tá tocando agora, que é a formalização. Quando formalização fizer uma análise lá dentro a gente consegue editar. O problema é que quando edita esse dado, eu preciso reprocessar no por isso que demorou mais. Então a gente teve que mexer no orquestrador papilona para reabrir. Esse é o ponto, tá? E e é isso.

**Ronaldo Dias:** О.

**Marcelo Rodrigues (Marcelinho):** Então é só terminar esse daí já a gente já consegue ativar em produção já tudo já. Mas já manda tudo.

**Ronaldo Dias:** Eh, Tati, até aproveitando, eh, o ponto do top aqui me ligou um alerta.

  
  

### **00:04:00**

  

**Ronaldo Dias:** Edição de endereço. Se eu edito o endereço de um lead top, ele precisa eventualmente comprovar residência, porque acho que hoje não comprova, né?

**Tatiana Nogueira:** hoje não comprovo. Eh, eu preciso perguntar paraa Bruna. Eu eu diria que sim,

**Marcelo Rodrigues (Marcelinho):** Nossa, bom ponto, hein?

**Tatiana Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** Isso impacta essa do Vini, hein?

**Ronaldo Dias:** É

**Tatiana Nogueira:** Eu acho mais seguro,

**Marcelo Rodrigues (Marcelinho):** Assim, eu acho que dá pra gente travar na dúvida.

**Tatiana Nogueira:** né?

**Marcelo Rodrigues (Marcelinho):** Dá pra gente travar if top, né? Vai, acho que dá para fazer,

**Ronaldo Dias:** topap a gente não faz agora,

**Vinicius Rodrigues:** Sì.

**Marcelo Rodrigues (Marcelinho):** né?

**Ronaldo Dias:** mas dá para correr atrás para ver porque é uma feature que talvez surja para top.

**Marcelo Rodrigues (Marcelinho):** É isso aí. Depois

**Ronaldo Dias:** É, como top éento,

**Tatiana Nogueira:** para

**Ronaldo Dias:** eu acho que a vontade de querer trocar o endereço é menor,

**Marcelo Rodrigues (Marcelinho):** é,

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** mas era bom entender.

**Marcelo Rodrigues (Marcelinho):** é, mas de qualquer forma tem um risco, né?

  
  

### **00:04:48**

  

**Tatiana Nogueira:** de

**Marcelo Rodrigues (Marcelinho):** Se ele troca o endereço, você vai ter que rodar algumas análises, né, de novo.

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** Então é uma coisa que a gente não previa lá, né? Bom, se bem que a gente já vai quando editar já vai rodar, né, Vini? Já vai reabrir, né?

**Vinicius Rodrigues:** Vai. A gente a gente só tem que entender se hoje a gente tá preparado para rodar a política de residência para ali stop, né? Pode ter ali alguma.

**Marcelo Rodrigues (Marcelinho):** Ah, verdade.

**Vinicius Rodrigues:** É, mas ótimo,

**Tatiana Nogueira:** Tô perguntando aqui. Aí eu te falo, Marcelinho.

**Luiz Morais:** pessoal, eh, tá tendo um spike lá em Tr de separar as políticas de renda e residência, viu? Vamos ficarem cientes, porque hoje é uma política só.

**Ronaldo Dias:** Boa. Não consegui participar do que eu tava tendo a BPM hoje cedo, mas era um que me interessava,

**Marcelo Rodrigues (Marcelinho):** Aí,

**Ronaldo Dias:** interessava bastante.

**Marcelo Rodrigues (Marcelinho):** Mas aí fica transparente, Luiz.

**Luiz Morais:** Não escutei, Marcelinho.

**Marcelo Rodrigues (Marcelinho):** Vai ficar transparente.

  
  

### **00:05:46**

  

**Marcelo Rodrigues (Marcelinho):** Como que é a ideia lá?

**Luiz Morais:** Rapaz, por enquanto vai ser ser só pelas flags. Agora futuramente vai ficar uma separação mais de código mesmo, porque hoje não dá para fazer tipo rollout eh de percentual, só dá para o zero ou 100%. E aí em breve, em breve não, daqui um tempo vai ser necessário algumas mudanças para facilitar esse rollout gradual. Não deve impactar muito vocês, deve ser talvez até o pessoal com ince mesmo. A gente por lá mesmo, a gente ajudar a chamada. É bom acompanhar, tá?

**Ronaldo Dias:** Boa. Valeu,

**Marcelo Rodrigues (Marcelinho):** Ah, beleza.

**Ronaldo Dias:** mano.

**Vinicius Rodrigues:** Beleza. Beleza. Passando aqui pra Mari.

**Mariana Munari:** Bom dia. Eu subi algumas tarefas na sexta da parte de do garantidor, né, da tela e aí sobrou só essa da parte de documento de identidade. Eu fiz aquele aquela correção, né, o ajuste que eu tinha comentado que eu tinha feito um ajuste no PR e aí deu problema nos outros PRs. E hoje mais cedo eu também fiz mais um uma correção na parte de da exibição dos documentos na parte geral, só para já aproveitei o PR que ele tava aberto porque era um fix pequeno.

  
  

### **00:07:12**

  

**Mariana Munari:** E aí eu já retomei essa da parte da exibição na hubidor, mas aí quando tiver uma tarefa de na parte do fronte, né, da parte de edição, sei sim, me avisem que aí eu posso trocar para puxar que é a prioridade, né?

**Ronaldo Dias:** Boa. Да.

**Vinicius Rodrigues:** Beleza, Luiz.

**Luiz Morais:** Opa, bom dia de novo, pessoal. A indônio só tem uma, mas somando com as de sexta que não aparecem aí, uma de quatro para produção, essa daí do backofice de reaproveitar a biometria pendente do garantidor com chec da pessoa de validade. O Vini até sugeriu e aproveitar outra parte que faz algo parecido, mas pelo que eu analisei, não contempla totalmente a questão do garantidor. A gente vai subir assim para resolver logo isso daí e deixar um card backlog para unificar. Eh, também mandei pra produção, tem aos PRs e da, deixa eu ver aqui 13:43. Não aparece aí porque foi sexta, ele tá tirando, que foi a rota para gerar o link de biometria do garantidor em Trust. também não dei paraa produção sexta, liberar em produção a edição de nome, telefone, e-mail do titular e travar a edição no início.

  
  

### **00:08:49**

  

**Luiz Morais:** A gente tinha mandado antes, eh, mas estava com botão edital oculto e também teve algumas mudanças aí, as pequenas mudanças. Ela acabou eh no final ela sendo aberta, ela abre o que acabei tirando a anotação aqui. Depois eu passo para vocês. Mas ela ela reabre o QYC analyses. Desculpe, ela trava depois que o Q Analysis eh depois do K analysis.

**Ronaldo Dias:** iniciou.

**Luiz Morais:** Isso, isso, isso. E ela abre o collect. Guerento. Poxa, eu misturei aqui, desculpa, era para acabar não trazendo passo depois para vocês, mas ela abre outro step de de do curso, né?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que é o Chain,

**Luiz Morais:** Desculpa aí porque são isso,

**Marcelo Rodrigues (Marcelinho):** né, do customer.

**Luiz Morais:** isso, isso. Desculpa aí porque acabou. São são quatro aqui. Eu misturei daí. Eh, também subi produção a 13, desculpe, 32. 41. Ô pessoal, vou pedir desculpa. Essa outra quarta aqui foi de trust que eu acabei fazendo uma skill de trust lá. Então foram três de orquestrador, tá?

  
  

### **00:10:08**

  

**Luiz Morais:** A terceira foi essa daí.

**Ronaldo Dias:** Boa.

**Luiz Morais:** Desculpa, desculpa. Pronto. Essa aqui está em code review,

**Ronaldo Dias:** О.

**Luiz Morais:** já tá testada. fiz os testes dela também pra gente revisar aí sobre para produção hoje. E eu também implementei e estou fazendo o teste agora dessa que está em development, que é da identificação da coleta do documento de identidade do garantidor de trust. resolusão misturado as informações.

**Vinicius Rodrigues:** Beleza.

**Ronaldo Dias:** Boa.

**Vinicius Rodrigues:** Passar aqui pro Renato para ver se tem algum ponto. Não tem pontos. p\*\*\*\*, pessoal, acho que do Bord é isso.

**Ronaldo Dias:** Agora, galera, acho que eu só queria tentar ver com vocês como que a gente se organiza, né? Eh, porque acho que a Mari tá finalizando o que o front que tinha do garantidor, isso habilita ela para poder apoiar a gente no fronte de edição. Eh, o Luís acho que também tá nas últimas tarefas ali, né? E agora eu não sei o quanto é paralelizável as coisas. Seria possível a gente paralelizar.

  
  

### **00:11:28**

  

**Ronaldo Dias:** Eh, o Marcelinho acho que já tá no na reta final ali do dos dados pessoais. O Vini iniciaria o de endereço. O endereço eu não lembro o front o Luiz já fez, né?

**Luiz Morais:** Ele tá feito, porém não testado. Tá só em draft.

**Ronaldo Dias:** Tá?

**Luiz Morais:** Yeah.

**Ronaldo Dias:** Porque aí talvez me ajudei aqui a pensar também, tá? Eh, daria para uma parte de vocês olhar pro endereço da garantia. o endereço da pessoa, desculpa, e um outro avançar para alguma outra edição, eh, sei lá, renda ou ou troca da garantia. Aí tô em aberto aqui com como a gente ataca isso. Acho que os dois são relevantes.

**Marcelo Rodrigues (Marcelinho):** é que os outros precisam de mais detalhamento, né,

**Ronaldo Dias:** É.

**Marcelo Rodrigues (Marcelinho):** refinamento de negócio, tipo sentar lá com o pessoal e e ver de novo, né, que nem a gente fez.

**Luiz Morais:** Eu acho que muita coisa em aberta assim, a gente fica um pouco lento. Tô sentindo a gente um pouco lento. Se puder, por exemplo, concentrar Marcelinho em Discovery, só Marcelinho V discovery ou Marcelinho só em Discovery e aí Marcelinho subir menos PR, a gente o discover que ele fizer passar pra gente codar, implementar, testar, entendeu?

  
  

### **00:12:49**

  

**Luiz Morais:** a gente se organizando dessa forma fica mais rápido,

**Ronaldo Dias:** Pode ser.

**Luiz Morais:** porque com muita coisa em paralelo, a semana passada mesmo a gente começou a umas três coisas, eu senti uma certa lentidão.

**Tatiana Nogueira:** Boa. Aí eu apoio o Marcelinho aqui. A gente puxar as agendas. Marcelinho, pode ser?

**Marcelo Rodrigues (Marcelinho):** É, eu acho que assim, tá bem encaminhado, mas é é mais a gente garantir. Aí o que que eu tava pensando, Ronaldo, da gente só ajustar as entregas para deixar os mais cabeludos e tipo com menos eh ganho pro final, né?

**Ronaldo Dias:** Sì.

**Marcelo Rodrigues (Marcelinho):** Porque, por exemplo, esse daqui, dados pessoais, então a gente fatiou até atualiza aqui a minha sugestão que a gente tava conversando, né? Tava com Vini e com eles conversando sobre isso. Então, dados pessoais é o que a gente já tá fazendo, ó. Telefone, email, já tá fechando os três. Endereço é esse ponto ali, eh, da gente editar. E aí com essa mesma característica, a edição pode ser feita pelo comercial até antes de no customer.

  
  

### **00:13:45**

  

**Marcelo Rodrigues (Marcelinho):** Começou no youror customer, você só pode editar depois em formalização, só dentro da tarefa de análise de formalização, porque aí de forma controlada facilita esse essa questão de refluxo,

**Ronaldo Dias:** Aham.

**Marcelo Rodrigues (Marcelinho):** senão a gente vai ter um monte de nuance que tem que ver em cada etapa onde que abre o que, né,

**Ronaldo Dias:** E, eu acho que essas trocas,

**Marcelo Rodrigues (Marcelinho):** pra gente evitar isso.

**Ronaldo Dias:** a grande maioria delas deve ser resolver até no your customer, muito provavelmente, tirando os não, desculpa,

**Vinicius Rodrigues:** Sim,

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** sim.

**Ronaldo Dias:** e-mail, formalização, pega lá em formalização,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** mas troca de endereço, coisas assim, eu acho que vai ser resolvido antes,

**Marcelo Rodrigues (Marcelinho):** Exato.

**Ronaldo Dias:** porque já para chegar no New York Customer precisa ser aprovado na isenção de residência. Então,

**Marcelo Rodrigues (Marcelinho):** Isso,

**Ronaldo Dias:** muito provavelmente aqui já se resolveu esse ponto quando chega depois de New York

**Vinicius Rodrigues:** Чму?

**Marcelo Rodrigues (Marcelinho):** isso é é que é que tem aquele detalhe que a gente falou de tipo ter

**Ronaldo Dias:** Customer.

  
  

### **00:14:34**

  

**Vinicius Rodrigues:** Угу.

**Marcelo Rodrigues (Marcelinho):** a opção, né? A eles falaram que existe assim raramente esse fato.

**Vinicius Rodrigues:** Inclus

**Marcelo Rodrigues (Marcelinho):** Então a entrega da funcionalidade em algum momento a gente precisa fazer porque senão a pessoa vai descartar o lead,

**Ronaldo Dias:** Yeah.

**Marcelo Rodrigues (Marcelinho):** né? Então seria ruim. É só questão do momento. Se a gente ainda fatia isso, ó, entrega só essa parte e deixa a poração para depois. A gente pode fazer assim também. பண்ண

**Vinicius Rodrigues:** Yeah. Inclusive, Ronaldo, a analista de formalização comentou que algumas as edições que ela faz de endereço em formalização geralmente são correções, onde o lead chegou faltando dado, por exemplo, faltando o número de endereço, ele foi aprovado pela flex, né? Ele foi isento, mas chega em formalização eh faltando número. E aí tava a gente tava discutindo com tava discutindo com Marcelin, que isso depende muito do canal, né? Por exemplo, first lowa não tem chance de chegar sem número, a gente trava. Os outros canais que a gente for abrir, talvez não tenha essa mesma validação.

  
  

### **00:15:33**

  

**Vinicius Rodrigues:** Então,

**Marcelo Rodrigues (Marcelinho):** B2B,

**Ronaldo Dias:** Às vezes pode vir por um parceiro ou um top,

**Marcelo Rodrigues (Marcelinho):** por exemplo,

**Vinicius Rodrigues:** por perfeito.

**Ronaldo Dias:** alguma outra coisa que a gente tem menos qualidade de dado.

**Vinicius Rodrigues:** Então, talvez seja alguma coisa que a gente já consiga adiantar para o comercial, então e minimizar o trabalho de formalização, ter que corrigir informação, sabe? Isso é isso é furos da esteira antiga que a gente não precisa ter aqui também, né?

**Ronaldo Dias:** Sim. É, eu pensando aqui, tá? Eh, eu acho que a edição de dados pessoais acho que vale pros dois ali. Eu acho que super válido. Endereço, eu acredito que momento atual boa parte vai resolver até o New York Customer, mas acho que a gente pode fazer o pós ali, formalização também. Eh, paraas outras entregas, se até o tô chutando aqui, acho que renda não deve ter uma relação com o Neor Customer, mas se renda, por exemplo, for mais simples até o New York Customer, a gente poderia ter uma entrega inicial de renda até o New York Customer, talvez ter placa, porque a gente já destrava alguma parte dos casos em que isso acontece e a gente vai dividindo a entrega de valor.

  
  

### **00:16:40**

  

**Vinicius Rodrigues:** Boa. de renda e dados profissionais. É muito importante eh envolver crédito, principalmente para entender se a gente já tem que ter a mesa de crédito pronta eh para ter atualização de renda, tá? Na antiga, quando atualiza renda, volta para crédito, porque crédito precisa reprficar. Eh, hoje a mesa ainda não foi, a mesa ainda não tá em produção, então talvez a gente tenha que ordenar as entregas aqui, né? Primeiro entrega a mesa e depois ataca esse essa edição que potencialmente gera um refluxo para

**Tatiana Nogueira:** Entrou agora mesa.

**Vinicius Rodrigues:** crédito.

**Ronaldo Dias:** É, a mesa acabou de entrar,

**Tatiana Nogueira:** É,

**Ronaldo Dias:** mas teria que ajustar esse refluxo.

**Tatiana Nogueira:** é,

**Vinicius Rodrigues:** A mesa entrou.

**Tatiana Nogueira:** vai ter. Entrou o quê?

**Vinicius Rodrigues:** Entrou para onde? Não, entrou assim. Entrou para onde? Mas fala assim.

**Ronaldo Dias:** PR

**Tatiana Nogueira:** Entrou pro buraco. Brincadeira. Não tem.

**Vinicius Rodrigues:** É porque é é para top não.

**Tatiana Nogueira:** Você ligou para fan, certo?

**Vinicius Rodrigues:** Então a gente não ligou enquanto enquanto não resolvesse aquela questão lá do do CRT,

  
  

### **00:17:31**

  

**Tatiana Nogueira:** Eu

**Vinicius Rodrigues:** do CR Ben, que o pessoal tava discutindo na trades querem isso,

**Ronaldo Dias:** ca mesa.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Vinicius Rodrigues:** que inclusive o Marcelinho até conversou com o Edu e já tem algumas alternativas ali,

**Tatiana Nogueira:** eu falei para ligar para top agora de manhã. Fortil não tá ligado,

**Vinicius Rodrigues:** não tá ligado?

**Tatiana Nogueira:** então tô por fora.

**Vinicius Rodrigues:** Porque isso isso era considerado um bloque, né? ali na TR a gente entendeu que era um bloco.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Tatiana Nogueira:** Então, eh, me marca na trad,

**Marcelo Rodrigues (Marcelinho):** É isso.

**Tatiana Nogueira:** por favor, para No.

**Vinicius Rodrigues:** Beleza.

**Ronaldo Dias:** Eh, acho que aqui Yeah. Tati, talvez a gente tenha um ponto que dá para negociar com a com a mesa, tá? Eh, hoje o que acontece não dá grayon lid. Eu não acho o fim do mundo formalização, olhar que esse valor tá eh maior do que o teto. O ruim é que não é política, né?

**Vinicius Rodrigues:** Não,

**Ronaldo Dias:** eenciar para crédito. A gente não tem essa pendência implementada,

  
  

### **00:18:21**

  

**Vinicius Rodrigues:** eu eu acho

**Marcelo Rodrigues (Marcelinho):** É, então

**Ronaldo Dias:** mas mas já filtra até o volume porque é menos lead que vai chegar pra mesa,

**Vinicius Rodrigues:** arrisco.

**Ronaldo Dias:** porque vai, a gente só vai ver quem chegou no final.

**Vinicius Rodrigues:** Mas então você,

**Ronaldo Dias:** Hoje a gente gasta energia com todo mundo no topo. Aí aqui é um ponto de opinião.

**Vinicius Rodrigues:** eu acho arriscado, né? Porque vai ter que se entendi, vai ter que ser no olho ali e ver se se ultrapassou os limites, certo?

**Ronaldo Dias:** É, se passou do, é do CR. O ruim que é difícil deles verem isso, né? CR não, né? É o valor solicitado, no caso, né? É acima da alçada do motor. Não seria isso?

**Vinicius Rodrigues:** E isso você isso exato.

**Ronaldo Dias:** Então é a partir de tal valor, toda operação eles precisam pendar para crédito primeiro. Seria esse o caminho automático é melhor, mas

**Vinicius Rodrigues:** Mas, mas desculpa, ô Ronaldo, acho que a gente misturou duas coisas.

**Ronaldo Dias:** tá.

**Vinicius Rodrigues:** Esse que você tá falando é referente à altera, a edição ou do CR do Ah,

  
  

### **00:19:20**

  

**Ronaldo Dias:** Não é esse da carteira da da carteira não,

**Vinicius Rodrigues:** tá. Ah, não, esse esse forma de crédito.

**Ronaldo Dias:** da tarefa de análise de crédito.

**Vinicius Rodrigues:** Então, esse da tarefa de crédito, o que eles queriam era eles não querem receber leads que já tá com CR bassin comprometido. E aí, eh, conversando com Marcelinho, a gente entendeu que dá para ter uma step eh, antes da análise manual de crédito e depois Ben para filtrar esses leads. Então a gente filtra ali e aí não vai não eh se se ultrapassar o o CRT, né, que é o CR Ben, a gente descarta. Eh, se não, a gente manda paraa mesa de crédito. É muito parecido com o que a gente tem no prop no proposal plan, a mesma chamada, a mesma chamada eh para pring só tem esse filtro adicional. E teoric é razoavelmente simples, tá?

**Ronaldo Dias:** Seria praticamente rodar o proposal plane para quem tomou greyzone ou é muito forte dizer isso?

**Vinicius Rodrigues:** Sim, mas tem que é é específico pro CRT,

**Ronaldo Dias:** Tem que ter esse filtro,

  
  

### **00:20:16**

  

**Vinicius Rodrigues:** pro CRB 100.

**Ronaldo Dias:** tá?

**Vinicius Rodrigues:** Outro outro outros limitadores que foram ultrapassados não tem problema, porque na mesa isso pode ser corrigido, mas a gente tem insumos para fazer isso eh tranquilamente ali, tá? Pricing retorna tudo. Quem filtra que não quer, quem filtra os com limitadores ultrapassados somos nós. Mas Pricing sempre retorna tudo.

**Ronaldo Dias:** Tá. Então,

**Marcelo Rodrigues (Marcelinho):** É, o ponto lá é assim,

**Ronaldo Dias:** M.

**Marcelo Rodrigues (Marcelinho):** o ideal, eu tava conversando com o Edu, é o motores responder. Tudo bem a gente botar chumbado a princípio do nosso lado, mas assim, o ideal no futuro era o motor só responder assim, quais imitadores podem ser sobrescritos pela mesa? Tipo isso, um output com uma string fixa disso. Porque a gente fala assim: "Ah, beleza, infringiu tal limitador, tá? Mas esse limitador aí na mesa pode sobrescrever?" Pode. Então eu deixo passar, senão eu bloqueio. É tipo proposal plan configurável.

**Ronaldo Dias:** É, é que no mundo ideal, ideal, ideal, a decisão final deveria ser a do motor.

  
  

### **00:21:19**

  

**Ronaldo Dias:** É, eu acho que se fosse para ter esse trabalho de dizer qual que pode ser sobrescrito pela mesa, acho que era melhor o motor já conseguir decidir 100% ali.

**Marcelo Rodrigues (Marcelinho):** Então não é melhor não,

**Ronaldo Dias:** Mas será que não?

**Marcelo Rodrigues (Marcelinho):** por causa da treta. O que que acontece? Conversei com ele, é uma treta de arquitetura, inclusive direcionamento. Se a gente coloca lá pring, pode fazer uma consulta de um uma precificação que já foi feita.

**Ronaldo Dias:** Aham.

**Marcelo Rodrigues (Marcelinho):** Ele não pode fazer uma precificação nova porque senão você começa a desvincular aqui, eles começam a fazer orquestração no motor, entendeu?

**Ronaldo Dias:** Tá.

**Marcelo Rodrigues (Marcelinho):** Esse é o grande ponto de diretriz lá, por isso que é um hard block assim, tipo, não pode ter uma consulta lá de algumas coisas justamente por isso. Então, a gente inverte a arquitetura nossa que vai fazer a chamada, nem que a gente coloque input, entendeu?

**Vinicius Rodrigues:** Na este antiga,

**Marcelo Rodrigues (Marcelinho):** É tipo isso,

**Vinicius Rodrigues:** por exemplo, vai como input e eles só computam lá dentro da da política.

  
  

### **00:22:10**

  

**Marcelo Rodrigues (Marcelinho):** isso, isso. Mas nesse cenário, por exemplo, hoje a gente não precisaria, eles poderiam falar paraa gente, a gente, a regra ainda tá dentro da política, né? A regra estaria dentro da política, ó, quais limitadores podem? A política tá falando. Agora aqui do nosso lado a gente só faz o filtro, né? Então já é como tá mais ou menos hoje, né? Que a política de crédito,

**Ronaldo Dias:** Ага.

**Marcelo Rodrigues (Marcelinho):** o a aprove crédito não quer dizer aprovei em crédito. Inclusive a gente tem que ver se as comunicações estão peradas certas no proposal plan, que o certo é o proposal plan. Ah, falar que o crédito o crédito foi aprovado.

**Ronaldo Dias:** Eu acho que a gente olha pro proposal choice para mandar comunicação,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Ronaldo Dias:** tá?

**Marcelo Rodrigues (Marcelinho):** Boa.

**Ronaldo Dias:** Não é o não é o provado no Eh,

**Marcelo Rodrigues (Marcelinho):** Perfeito.

**Vinicius Rodrigues:** Isso é isso aí.

**Ronaldo Dias:** gente, eu tenho uma outra na sequência aqui. Tati, que que você acha de como a gente se organiza aqui?

  
  

### **00:22:59**

  

**Ronaldo Dias:** Eh, temos dois temas, então, pra gente talvez precise ver. Eu já talvez iria nesse caminho desse step intermediário pra gente já resolver essa questão.

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** Eh, só que precisamos precisa ser priorizado. E aí temos edição, então o Marcelinho poderia puxar o discovery. А

**Tatiana Nogueira:** Não é melhor resolver isso, segurar um pouquinho discover e aí eu tento ajudar no discover.

**Vinicius Rodrigues:** Ó, sendo sendo prático, gente, se se for para ligar a mesa, eu posso já criar TEP e simplesmente só mandar pra mesa ali que tem uma pelo menos alguma oferta, porque se tem pelo menos alguma oferta significa que o CRT não foi comprometido. E aí depois a gente refina esse refina isso, tá? Porque porque que é, pô, é porque no fim eles querem que você olhe para cada limite.

**Ronaldo Dias:** Yeah.

**Vinicius Rodrigues:** Ador. Agora eu vou ver se só vou ver se pô tem oferta. Significa que CRT tá OK. Mando pra frente. Basicamente isso. Então é bem simples e a gente já destrava crédito.

  
  

### **00:24:09**

  

**Marcelo Rodrigues (Marcelinho):** M.

**Ronaldo Dias:** Então vamos fazer para tirar do caminho. É que eu tô preocupado com a edição, que a gente precisaria concluir a edição do dos dados, pelo menos a maior parte deles o ideal tudo até o fim do mês. E hoje é dia 16, temos um feriado no meio do caminho.

**Vinicius Rodrigues:** Sim.

**Ronaldo Dias:** Esse é o desafio do cobertor curto aqui.

**Vinicius Rodrigues:** Eu eh eu acho assim, Ronaldo, essa essa parte como é simples, três horinhas já dá para começar a testar.

**Ronaldo Dias:** Ah, então então manda bala,

**Vinicius Rodrigues:** É papo de papo de fixa.

**Ronaldo Dias:** mano. A discussão tá maior do que eu do que eu fazer.

**Vinicius Rodrigues:** É, é.

**Ronaldo Dias:** Então manda bala aí, cara. Vamos destravar esse ponto.

**Vinicius Rodrigues:** Beleza.

**Ronaldo Dias:** Belê, gente, preciso ir paraa outra. Vamos conversando mais aí, Vini, as como você vai estar puxando essa, né? Acho que se o Luiz e a Mari liberar antes, se você já quiser derivar alguma a parte do que você refinou ali para eles, eh, acho que é válido.

**Vinicius Rodrigues:** Boa.

**Ronaldo Dias:** Belê,

**Vinicius Rodrigues:** Beleza.

**Ronaldo Dias:** valeu, galera. Falou.

**Vinicius Rodrigues:** Valeu,

**Marcelo Rodrigues (Marcelinho):** pessoal.

**Luiz Morais:** Valeu, pessoal.

**Ronaldo Dias:** Yeah.

**Marcelo Rodrigues (Marcelinho):** Yeah.

**Luiz Morais:** M.

  
  

### **A transcrição foi encerrada após 00:25:16**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
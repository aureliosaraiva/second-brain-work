# **ð Observações**  

 set. 14, 2026

## **\[Orchestration\] Refinamento Técnico**

convidado [Mateus Alcova](mailto:mateus.alcova@creditas.com) [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Renan Santos](mailto:renan.santos2@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Mariana Munari](mailto:mariana.sampaio@creditas.com) [Vinicius Rodrigues](mailto:vinicius.souza1@creditas.com) [Erika Miwa Takahama](mailto:erika.takahama@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [~~Tatiana Nogueira~~](mailto:tatiana.nogueira@creditas.com) [~~Raul Sobota~~](mailto:raul.sobota@creditas.com) [~~Naionara Ramos De Maceda~~](mailto:naionara.maceda@creditas.com)

Anexos [\[Orchestration\] Refinamento Técnico](https://calendar.google.com/calendar/event?eid=ZzA4dTdpb3Y2dWU5NWJpZTZzM29idWRkMGRfMjAyNjA5MTRUMTgwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1LvBKjyOqTPySv9WFSy321LuHDVZ85OifMd-RPz0Pq8Q/edit?usp=drive_web&tab=t.jtnsgk6oukqx) 

  
  

### **Resumo**

Revisão de comportamento da Grayzone e alinhamento de iniciativas com integração de refluxo automático  
  
**Análise da Grayzone e Iniciativas**  
Componentes de renda deixaram de exigir aprovação manual no ambiente Stage. Equipe revisou o desempenho positivo do Pix no Sniper.  
  
**Integração do Refluxo Automático**  
Solução verificará alterações de condições entre orquestrador e nova versão. Tarefas anteriores foram tornadas redundantes e serão reaproveitadas.  
  
**Modal e Regras de IQ**  
Pull Requests para criação do modal de edição foram abertos. Inconsistências em saídas de IQ exigem mitigação temporária em flags de entrada.

  
  

### **Decisões**

## **Alinhada**

  - **Adoção do mecanismo de refluxo automático** Ficou alinhado utilizar a implementação de refluxo automático do Marcelinho para rastrear alterações de proposta e acionar os fluxos de formalização, substituindo e descartando as tarefas manuais redundantes anteriores.
  - **Alteração na origem da flag de IQ** A equipe alinhou alterar a flag de input de IQ externo para utilizar os dados de aquisição informados pelo cliente no formulário, contornando o envio fixo como falso enquanto os motores não são corrigidos.

  
  

### **Próximas etapas**

  - \[Renato Filippelli\] Questionar time Trust: Perguntar ao time de Trust ou Risk sobre as mudanças observadas nas análises de renda e residência. Verificar se houve alterações na política ou nos mocks de teste para justificar o comportamento atual.
  - \[Vinicius Rodrigues\] Validar refluxo automático: Testar o mecanismo de refluxo automático implementado por Marcelinho no ambiente de stage. Validar se a integração com a alteração de proposta funciona corretamente sem falhas.
  - \[Gustavo Bertolino\] Resolver regra IQ: Definir um desfecho para o problema de aplicação incorreta das regras de IQ pelo time de Motores. Alinhar com Renan a correção do fluxo e a semântica da flag de input enviada para as políticas de contrato.

  
  

### **Detalhes**

  - **Comportamento da Grayzone e Análise de Renda e Residência**: Renato Filippelli notou que, no ambiente Stage, componentes como renda e residência não exigem mais a passagem por operações assistidas e aprovação manual de renda, diferindo do comportamento anterior. Vinicius Rodrigues explicou que, antigamente, os widgets de renda e residência retornavam Grayzone automaticamente porque a análise automatizada não estava implementada e o mock de GRON era chumbado pelo time de auto equity. A equipe concluiu que novas políticas devem estar executando as análises automaticamente agora, e Vinicius Rodrigues propôs questionar o time de Trust (risco) no canal do Prodtech para confirmar se houve alteração nos componentes.
  - **Status das Iniciativas da Semana e Métricas do Sniper**: A equipe revisou os três objetivos principais planejados: implantação de IQ externo V0 pós-assinatura, cadastro e edição de débitos veiculares, e correção de bugs do Sniper e OTP. Mateus Alcova relatou que a conversão do Pix no Sniper está com um desempenho positivo e com pouquíssimos usuários caindo em telas de erro, conforme dados verificados no Datadog MCP. Além disso, Mateus Alcova informou que está trabalhando nas solicitações de Pull Request (PRs) do OTP que se encontram em revisão de código, enquanto Gustavo Bertolino direcionou a pauta para discutir o refluxo automático.
  - **Integração do Mecanismo de Refluxo Automático com Alteração de Proposta**: Vinicius Rodrigues detalhou o alinhamento feito com Marcelinho e Mari sobre o mecanismo de diferença (diff). A solução utilizará o recurso implementado por Marcelinho para verificar se as condições foram alteradas entre a versão conhecida pelo orquestrador e a nova versão após a conclusão da etapa de mudança de proposta, substituindo a verificação manual de mudança de versão da API. Vinicius Rodrigues confirmou que Marcelinho já implementou o loop de etapas de formalização e a chamada ao backoffice em caso de Grayzone, tornando redundantes algumas tarefas anteriores que serão reaproveitadas ou encerradas. Vinicius Rodrigues assumiu a responsabilidade de testar essa integração em Stage, enquanto Renato Filippelli mantém PRs abertos no orquestrador relacionados à escolha de proposta com titularidade.
  - **Desenvolvimento e Implementação do Modal de Edição de Proposta**: Gustavo Bertolino detalhou o andamento do épico de edição de proposta, explicando que Mari está ajustando elementos de tela que ficaram desalinhados com o Figma. Gustavo Bertolino abriu Pull Requests para a criação do modal, simulações e persistência de oferta, mantendo o modal desabilitado no código para permitir a liberação contínua sem depender de outras tarefas, deixando uma tarefa separada para plugar o botão de acesso. Sobre sugestões de melhorias na experiência do usuário trazidas por Raúl (como toasts de reanálise), a equipe avaliou que não configuram impedimentos (blockers) e podem ser tratadas em interações futuras, restando como foco principal validar a solução em Stage.
  - **Ajustes e Inconsistências na Regra de IQ Externa**: Gustavo Bertolino relatou uma inconsistência em que o time de motores está enviando incorretamente resultados falsos para saídas de IQ quando as regras não são aplicadas de forma correta, o que pode causar o salto (skip) indevido de validações essenciais de IQ. Para mitigar o problema temporariamente e evitar viés nos motores, a equipe está alterando a flag de entrada da política de contrato (atualmente chumbada para falso) para buscar dados de aquisição informados pela pessoa cliente no momento da criação do lead. Vinicius Rodrigues ponderou que os dados informados pelas pessoas clientes não são totalmente confiáveis e que o motor deveria se basear em bureaus e chamadas externas. Citando um caso identificado por Renan em que um lead possuía gravame ativo mas o IQ externo retornou falso, Gustavo Bertolino destacou que um mecanismo de salvaguarda do time de BSP LO impede o desembolso caso haja gravame ativo, e planejou buscar uma resolução definitiva com o time de motores no mesmo dia.

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=9AfzZa8KyXVzS8bUDfR9DxISOBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 14, 2026

## **\[Orchestration\] Refinamento Técnico - Transcrição**

### **00:01:45**

  

**Mateus Alcova:** E aí, turma, será que vai rolar fim?

**Vinicius Rodrigues:** Opa, tarde, Mat. Então, acabei de perguntar ali.

**Mateus Alcova:** Ah, boa. Eu fiquei acompanhando se alguém entrar.

**Vinicius Rodrigues:** Eles também estão no escritório, né? Às vezes demora achar conseguir uma sala.

**Mateus Alcova:** О. Всё. M. Chovendo aí em São Paulo, Renato. bastante é aqui. Tão pouco também.

**Renato Filippelli:** Cara, acho que bastante não, mas tá chovendo, mano. Tá triste.

**Mateus Alcova:** Boa, Climão. Ah, aqui pra gente agora no refim, eh, mais talvez das próximas iniciativas, né? Não sei se Ah, quer discutir sobre Hum.

**Renato Filippelli:** do que a gente tinha do da semana passada.

**Mateus Alcova:** M.

**Renato Filippelli:** É, não sei onde tá a Tati Renan, cara. Em Person vai ser treta, mas enfim. Eh, eu não lembro o que a gente tinha para semana passada, se a gente fechou tudo ou tem algum alguma coisa que a gente possa discutir aqui do que foi planejado para semana?

**Mateus Alcova:** Deixa eu ver se eu consigo trazer algo também.

  
  

### **00:06:55**

  

**Mateus Alcova:** Pera aí.

**Renato Filippelli:** Ô Vini, uma dúvida do Grayzone lá, faz tempo que tá dessa forma do Não passa pelo backofice,

**Vinicius Rodrigues:** Uhum. Você o quando você fala que você faz end lá do custom journey web, né? O script.

**Renato Filippelli:** não é? Simulando mesmo.

**Vinicius Rodrigues:** Ah, simulando. Pô, achei que era o automático. É porque eh depende dos dep é porque os os moxs esses que dão o retorno GRON depende de alguns parâmetros que você fornece, né? Então, por exemplo, o CP que eu te passei é o CP que faz retornar GRON. Qualquer outro CP da fase,

**Renato Filippelli:** Mas faz tempo que tá sem.

**Vinicius Rodrigues:** acho que sempre foi assim. Inclusive esse moque,

**Renato Filippelli:** Não,

**Vinicius Rodrigues:** esse moque de GRON da política de contrato, ele é do time de auto equity. A gente nem precisou fazer nada, a gente só seguiu com a mesma configuração.

**Renato Filippelli:** cara, eu sempre precisei entrar em operações assistidas e aprovar minhas renda e alguma coisa. Hoje eu não precisei fazer isso. Stage, é isso que eu tô achando estranho,

  
  

### **00:08:07**

  

**Vinicius Rodrigues:** Ah,

**Renato Filippelli:** entendeu?

**Vinicius Rodrigues:** pô, você tá falando de renda, renda e residência. Verdade, pô.

**Mateus Alcova:** É isso é estranho mesmo.

**Vinicius Rodrigues:** Bom ponto, não é?

**Mateus Alcova:** Isso é estranho.

**Vinicius Rodrigues:** É porque que acontece antes quando quando o pessoal ligou lá o os wid de renda e residência, eles sempre retornavam Greyzone na análise automática, porque ainda não tinha análise sendo feita, então o GRON era chumbado.

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** Eh, então é é isso que mudou.

**Mateus Alcova:** entendi.

**Vinicius Rodrigues:** Bom ponto aí, o Renato.

**Renato Filippelli:** Mas mudou o moque ou tem política agora?

**Vinicius Rodrigues:** Não, não tinha moque, era, acredito que deve ter política agora executando ali as análises.

**Mateus Alcova:** Ah,

**Vinicius Rodrigues:** Pô,

**Mateus Alcova:** entendi.

**Vinicius Rodrigues:** cara, verdade, eu nem me toquei. Eu tô criando Lídia doidado aqui e antes eu tinha que sair aprovando cada uma das tarefas de renda e residência.

**Renato Filippelli:** Ja.

**Mateus Alcova:** Doido, né, cara? Yeah.

**Vinicius Rodrigues:** É, devem ter implementado alguma coisa.

**Renato Filippelli:** Esse deve que me preocupa.

  
  

### **00:09:06**

  

**Vinicius Rodrigues:** É, pois é,

**Renato Filippelli:** Eh,

**Vinicius Rodrigues:** né? Será que vale pingar eles e perguntar se houve alguma mudança?

**Renato Filippelli:** mas eles quem?

**Vinicius Rodrigues:** O time de Trust,

**Mateus Alcova:** Oh ja.

**Vinicius Rodrigues:** eles que são responsáveis pelos componentes de renda e residência.

**Renato Filippelli:** Eu vou mandar uma trad lá. Trust. Trust é risk. É risk. É, né?

**Vinicius Rodrigues:** Isso.

**Renato Filippelli:** Tô perdidinho hoje.

**Vinicius Rodrigues:** Aham.

**Renato Filippelli:** Verson aqui,

**Vinicius Rodrigues:** Não,

**Renato Filippelli:** pelo amor de Deus.

**Vinicius Rodrigues:** mas é isso mesmo. Eh, dá, mas dá para perguntar eles ali no canal, no canal de Prodtech também. Todo mundo do time de Trust tá lá.

**Renato Filippelli:** Era rend vistoria, né, que aparecia.

**Vinicius Rodrigues:** Isso.

**Mateus Alcova:** Isso aí não render residência, né? Vistoria.

**Vinicius Rodrigues:** Pô, é nada a ver.

**Mateus Alcova:** Vistoria é a parte daí, Renato, que aí é depende de do seu moque mesmo, né?

**Vinicius Rodrigues:** É, aí se é o @a deles.

**Mateus Alcova:** Como que é para entrar em vistoria?

  
  

### **00:10:23**

  

**Mateus Alcova:** Que que precisas fazer?

**Vinicius Rodrigues:** Vistoria tem aí são as placas,

**Mateus Alcova:** V São as placas do carro,

**Vinicius Rodrigues:** né?

**Mateus Alcova:** né?

**Vinicius Rodrigues:** Acho que o isso o prefixo para rejeitar

**Mateus Alcova:** Entendi. Perfeito.

**Vinicius Rodrigues:** na na isenção de vistoria é tava eh placa iniciadas com CRJ.

**Mateus Alcova:** Legal. Esse é o único caso que a gente não tá estressando tanto, né? A gente fez esqueceu dele, cara. A gente esqueceu de vistoria, bicho. Ai, velho, muito bom,

**Vinicius Rodrigues:** Assim como os clientes, né, quem cai precisa fazer vistoria, são poucos que que concluem.

**Mateus Alcova:** né? Bom, mas eh sobre o o foco, a a pergunta do Renato lá, né? Eh, a gente tinha três objetivos, né? Deixa eu saiu da tela aqui. Que droga. Pera aí. Então, é implantar Q externo V0 após assinatura, é implantar cadastro, edição de débitos veiculares e o sniper bug bug speaks e OTP. Aí, tipo, trazendo o meu lado do sniper, eh, a parte do Pix, cara, tá bem legal assim.

  
  

### **00:11:49**

  

**Mateus Alcova:** Nossa, conversão tá, pelo que eu tô olhando aqui no MCP do data Dog, tá? Eu não executei a carry da que o Ronaldo criou lá, né? M. Mas tá bem legal assim, pouquíssimos usuários caiu na tela de erro. A gente conseguiu um retorno bem positivo nessa parte aqui, sabe? E o OTP eu tô começando, cara, tipo, tem bastante coisa para mexer, tem as PRs em code review que eu tô mandando lá e já tô vendo coisas em paralelo que eu fui descobrindo. Abri uma trad no canal ali do ProTech e tem lá a a discussão, se vocês quiserem ver mais, tá? Mas é mais isso que tá rolando assim no nessa parte dele V2. Me sentind na DV2 aqui.

**Gustavo Bertolino:** É, a gente tá fazendo algum checkpoint, alguma coisa? Eu não não entendi.

**Mateus Alcova:** É, mas para ver se tem algum assunto para refinar, Go.

**Renato Filippelli:** É o que eu trouxe é que o que a gente tinha planejado pra semana passada, se a gente tem alguma coisa para repassar e a gente aproveitar o momento de agora, que aqui no Person conseguir entrar nas agendas.

**Gustavo Bertolino:** É, por exemplo, aquela parte que o Marcelinho tá implementando de refluxo automático, seria interessante a gente ver para casar com com a edição de proposta,

  
  

### **00:13:10**

  

**Vinicius Rodrigues:** É ele.

**Gustavo Bertolino:** porque eu tive que parar inclusive os PRs de back endá implementando lá.

**Vinicius Rodrigues:** Boa. Ali depois da dele, ele criou uma agenda comigo e a e a Mari e ele explicou tudo que ele tá fazendo, como é que vai funcionar o mecanismo de DIF. E inclusive a gente já alinhou como isso vai casar com a iniciativa de de alteração de proposta. Então, basicamente, acho que a ideia nossa inicial era entender como que a proposta mudou, se a version da Lap mudou. Agora, o que a gente vai fazer é usar esse recurso como a Marcelin tá implementou, né, que ele vai nos dar a resposta se o conditions foi alterado entre a versão entre a entre a versão que a que o orquestrador conhecia e a nova versão depois que depois que o cliente concluir a etapa de mudança de proposta.

**Gustavo Bertolino:** É, entendi que é no dado o mesmo step,

**Vinicius Rodrigues:** E aí quando

**Gustavo Bertolino:** né, ele ele faz esse rastreio da versão, né, démo que você quer fazer o rastreio, né?

**Vinicius Rodrigues:** perfeito. Eh, daí quando entende que muda que mudou alguma coisa, esse próprio mecanismo queid que identifica o DIF já chama o a o trecho de código que vai executar o workflow ali de abrir a tesque de formalização e e formalização backoffice também.

  
  

### **00:14:30**

  

**Vinicius Rodrigues:** Então já tem toda essa inteligência. O Marcelin inclusive já implementou. O que a gente tem que fazer agora é conseguir testar em stagem para depois retomar aí para pros testes da iniciativa de mudança de proposta, tá? Mas já tá bem adiantado. Угу.

**Gustavo Bertolino:** É porque eu coloquei justamente esse que essa visão, né, do refluxo automático que ele criou em uma dessas tesques aqui. Eu acho que foi nessa aqui inclusive, porque a depender de como ele já estruturou isso, Ah, ou essas tesques vão vão ter algum ajuste ali do que vai ser implementado de fato ou vão morrer, porque se o Marcelinho fez lá com toda a implementação já atendendo a a o a edição de proposta, aí eu entendo que já estaria pronto para fazer ali o fluxo de edição, né?

**Vinicius Rodrigues:** É, é, eh, a tes vai morrer, tá? Porque meio que tudo que a tese que pedia para fazer já foi feito. A gente só vai reaproveitá-la para ser a tese que de acompanhamento para entender essa integração ali do do da alteração de proposta com mecanismo no Marcelin vai funcionar corretamente. Então eu inclusive até puxei essa tesc para mim já para poder fazer esse papel aí de testar e entender se tá tudo certo.

  
  

### **00:15:50**

  

**Vinicius Rodrigues:** Mas é é vai mudou mudou mesmo o o escopo ali agora mudou

**Gustavo Bertolino:** Sim.

**Vinicius Rodrigues:** um pouco depois que o Marcelin viu com essa nova proposta aí.

**Gustavo Bertolino:** Tá. Mas o o loop de a lógica ali de steps de de formalização que vai reexecutar a política e depois para chamar backof se se der gray zone, a gente teria que fazer isso de qualquer maneira, né?

**Vinicius Rodrigues:** Já tá feito.

**Gustavo Bertolino:** Ah,

**Vinicius Rodrigues:** O Marcelinho se adiantou quanto a isso,

**Gustavo Bertolino:** entendi.

**Vinicius Rodrigues:** já puxou essa. Ele já sabia o que precisava ser feito e aí ele já incluiu um escopo ali da das alterações

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** dele.

**Gustavo Bertolino:** é isso que não tinha claro. Para mim, ele só tinha feito o alicerce mesmo, sabe? Do tipo, ó, vai atender,

**Vinicius Rodrigues:** É.

**Gustavo Bertolino:** vai atender a edição de proposta. Mas aí eu não tinha entendido se ele já tinha feito a parte dos steps ali,

**Vinicius Rodrigues:** É perfeito.

**Gustavo Bertolino:** então ele já se adiantou mesmo,

**Vinicius Rodrigues:** É, você adiantou. Aí eu tô tentando testar.

**Gustavo Bertolino:** tá?

**Vinicius Rodrigues:** O Renato tá com PR aberto ali em no orchestrator, né, Renato?

  
  

### **00:16:47**

  

**Vinicius Rodrigues:** O PR do Ai, até esqueci o PR do, ah, deixar em paralelo a proposta, a escolha da proposta com titularidade. Mas depois que ele terminar de testar em stage, eu já avanço para esse teste aí do do PR do Marcelinho. tem muito PR aberto, então tem que fazer com muito cuidado ali.

**Gustavo Bertolino:** É, então aqui, ó, olhando pro épico de edição, como O Marcelinho já já se adiantou com relação aos steps. Eu entendo que isso aqui, essas duas vão morrer. Aí daria para ficar com a de rollout, então para acompanhar esse essa subida, entendeu? Porque a Mari já tá atacando ali a parte do modal mesmo de edição, entendeu?

**Vinicius Rodrigues:** Perfeito. É isso mesmo. Tá no teu nome.

**Gustavo Bertolino:** Aí do lado do lado do modal eu que que eu fiz, né? já abriu os dois PRs ali que cria o modal e faz as chamadas ali para paraa simulação e o a persistência de de oferta. E aí a Mário tá fazendo alguns ajustes ali de tela que acabou eh ficando descasado com o que tá lá no Figma, tá? E aí, que que eu fiz? У.

  
  

### **00:17:59**

  

**Gustavo Bertolino:** modal, a gente subindo, ele não ele sobe ainda desabilitado, ou seja, a gente não vai habilitar ainda o botão para entrar nesse modal de edição, tá? Essa é a maneira como eu fiz para pra gente conseguir eh escoar código sem ficar dependendo de outras tarefas, tá? Aí a tarefa que habilita, que pluga o botão lá com o modal de edição, aí eu deixei nessa tarefa separado aqui, tá?

**Vinicius Rodrigues:** Beleza.

**Gustavo Bertolino:** Aí tem essas duas de melhorias que é mais coisa que o Raul trouxe lá no início de desses desses toasts aqui, né, de quando entrar lá naquela naquele fluxo de alteração, de edição, eh, aí a tela deveria ter esse toast aqui de reanálise. Aí a gente pode avaliar se dá para entrar agora ou se for complexo a gente vai a gente fala para colocar em seguida ou numa próxima interação ali de trabalho, tá? Mas entendo que isso aqui é mais tipo, não é não é bloque. Eu acho que é uma uma coisa que a gente poderia traria traria uma uma melhoria de de experiência ali de X, mas não, eu entendo que não deveria não deveria ser block.

**Vinicius Rodrigues:** Bom, então acho que essa essa iniciativa aí tá bem encaminhada, então acho que o maior trabalho ali mesmo é só validar bem mesmo a solução em stage, né?

  
  

### **00:19:36**

  

**Vinicius Rodrigues:** Tem muito detalhe ali, importante. E tem toda essa questão do do mecanismo do Marcelin também, que é tem que fazer bastante teste para entender se se não tem nenhum furo.

**Gustavo Bertolino:** Ja.

**Mateus Alcova:** Bo te duas prioridades da semana ali também no canal, né?

**Vinicius Rodrigues:** Que que seria ajustes em em Q externo, ainda ficou alguma coisa pendente de Q externo?

**Gustavo Bertolino:** Ah, então, eh, isso aí o que que tá acontecendo, né? A questão lá do IQ é o time de motores, eles estão eh enviando alguns eh outputs como eh como verdadeiro. Deixa eu pegar aqui o cenário. Em em resumo, eles não estão aplicando a regra corretamente. Aí a gente tá questionando eles quanto a o que que tá fazendo a regra vir como falsa e quando, na verdade deveria vir como true. Entendeu? O output ali de Q. E isso interfere aqui no nosso fluxo, né? Porque pensa, se vier false, ele vai dar o skip ali na validação de quê? Podendo ser um lead que porventura tem teria que passar pela pela validação, né? M. Então, o que que a gente tá fazendo do nosso lado aqui para meio que cercar o problema, cercar o as possibilidades, né?

  
  

### **00:21:08**

  

**Gustavo Bertolino:** aquele, aquela flag de input, aquela flag de Q que a gente manda no input da política de contrato, atualmente ela tá chumbada para false. Perfeito.

**Vinicius Rodrigues:** Beleza.

**Gustavo Bertolino:** Então, a gente tá mudando isso para fazer com que a gente busque o dado de acquisition, que tem um dado lá de um campo lá de débito,

**Vinicius Rodrigues:** Так.

**Gustavo Bertolino:** que a gente consegue que o que o que o cliente imputa isso no momento que ele faz o a criação do lead. Então ele ele ah, você tem alguma dívida, você tem algum outro empréstimo aberto, alguma coisa assim. Aí se ele coloca isso, a gente vai fazer o com que essa flag passe a se basear nesse campo aqui para então enviar esse input, esse esse campo de input lá para para motores, para não envzar motores, entendeu? Mas motores, na verdade, deveria fazer a validação a partir de eh da execução das regras deles baseados em birôs, em em chamadas externas ali, não por esse campo, entendeu? Esse campo é um indicativo, mas ele não é o algo que deve ser exaustivo para eles tomarem uma decisão. Não sei se você entendeu o ponto.

**Vinicius Rodrigues:** Ficou, ficou claro. Inclusive, eh, essa informação que o cliente imputa no lead form, se tem que a gente usa para entender se a e que ou não, é uma ela não é nada confiável, né?

  
  

### **00:22:30**

  

**Gustavo Bertolino:** Exato.

**Vinicius Rodrigues:** Então assim, eh, eu sei que hoje na política de contrato eles olham se o veículo tem um gravame. Isso já não é o indicador que tem que tratar IQ externa.

**Gustavo Bertolino:** Então aí a gente pegou casos em que o lead tem algum algum algum condicionante ali para para ele ser entendido como tendo e q e aí motor estava retornando falso.

**Vinicius Rodrigues:** Putz. É, então

**Gustavo Bertolino:** E aí a gente pegou isso no em alguns logs ali de amostragem, aí a gente tá em cima deles, né? Faló pessoal, como que tá como que tá o funcionamento dessa regra afinal, né? Que que condiciona ali a o o valor pro output, né? De Q,

**Vinicius Rodrigues:** entendi agora.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Vocês estão ainda tão tentando estressar com eles? Como que tá a regra hoje, né?

**Gustavo Bertolino:** É, então aí,

**Vinicius Rodrigues:** Ô, sacanagem.

**Gustavo Bertolino:** tipo, é isso que a gente tá meio que eh tentando fechar com eles,

**Vinicius Rodrigues:** Não.

**Gustavo Bertolino:** entendeu?

**Vinicius Rodrigues:** Beleza.

**Gustavo Bertolino:** Ó, tá vendo, ó? O na trad aqui, né? a gente, o Renan pegou um lead, depois eu acabei e consegui pegar esse mesmo, essa mesma lap o cliente informou o IK no Lform e a política encontrou o Gravame.

  
  

### **00:23:49**

  

**Gustavo Bertolino:** política entendeu que ela que ele tinha gravame ativo, porém no campo h external eh IQ ele retornou falso.

**Vinicius Rodrigues:** M.

**Gustavo Bertolino:** Então pode ser que motores retor assim eh o DS não interfere em nada ali. Então, muito provavelmente Motores não aplicou a regra corretamente e mandou esse lead como como não tem de quio que para não ter eh

**Vinicius Rodrigues:** Entendi.

**Gustavo Bertolino:** nenhum eh nenhum nenhum campo que atrapalha a decisão do motor, a gente pegou esse campo de flag q, né, que vai no input, falar:"Ó, pera aí, então vamos já para não enviezar o motor, vamos já meio que corrigir aqui do nosso lado o que a gente o que a gente consegue corrigir." E aí essa flag atualmente ela tá indo sempre como falci, né? Aí o Renan, a gente alinhou de ah, vamos pegar do do de acquisition o que que o cliente coloca lá e essa a gente passaria a colocar nessa flag um um valor baseado no que vem lá no no litform, entendeu?

**Vinicius Rodrigues:** Então qualquer valor acima de zero vai ser considerado com a flag de 3 4,

**Gustavo Bertolino:** é que o cliente tem é um indicativo de que o cliente tem que ele ele ele

**Vinicius Rodrigues:** né?

**Gustavo Bertolino:** informou isso, né?

  
  

### **00:25:08**

  

**Gustavo Bertolino:** Mas aí que tá, eu tô tentando entender com motores também que qual que é a semântica desse campo, né? Porque às vezes eles estão entendendo como uma flag de habilitar ou não a regra, entendeu? Independente de ele ter e ter ou não,

**Vinicius Rodrigues:** Sim.

**Gustavo Bertolino:** sabe?

**Vinicius Rodrigues:** Uhum. Ué, tá zoado, cara. E o que que acontece com esses leads que tinha que tinha gravame, né? Tem IQ, mas que a Mas que a gente deu skip. Como que esses como que vocês conseguiram pegar esses casos?

**Gustavo Bertolino:** Então o a gente pegou pelos logs aqui, mas eu acredito que o pessoal lá de BSP LO eles, pelo que eu entendi do Renan, eles seguram lá

**Vinicius Rodrigues:** Tá boa.

**Gustavo Bertolino:** porque acho que Se tiver gravando ativo, nem nem nem ocorre o desembolso de fato, entendeu?

**Vinicius Rodrigues:** Perfeito.

**Gustavo Bertolino:** Aí seria esse o goleiro para esses leads. Aí por isso que eu até porque na sexta eu ten tinha até pedido pro Renan falou:"Ó, desabilita a regra que permite entrar leads com IQ aqui, né, na Nova Esteira, né, porque a gente pegou esses cenários, né? Aí ele falou:"Não, não precisa porque tem um goleiro lá do do lado de L que trava o desembolso para esses lees, né? É, mas tá tá tá bem chatinho assim de de fechar isso, cara.

**Vinicius Rodrigues:** Tem que aproveitar o impression se de motor estiver aí,

**Gustavo Bertolino:** É,

**Vinicius Rodrigues:** dá para sentar e ver essa regra,

**Gustavo Bertolino:** eu eu tô eu tô com a esperança de que isso ocorra,

**Vinicius Rodrigues:** porque Sim M.

**Gustavo Bertolino:** tá? Mas é isso aí, tipo, o Fernando até deu um retorno aqui, vou ver aí. Vou tentar dar um desfecho ainda hoje sobre isso, assim, sabe? Aí eu já vou perguntar pro Renan como que a gente vai fazer, né?

**Vinicius Rodrigues:** Beleza. Acho que é isso. Acho que as outras iniciativas que a tá da semana passada foram foram concluídas, tá? a de edição de débito, por exemplo. Então, agora só dar continuidade mesmo nessa de edição de proposta.

**Gustavo Bertolino:** Bom, beleza, pessoal. Então vou seguir uns trabalhos aqui.

**Vinicius Rodrigues:** Beleza, fechou. Valeu, gente.

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** Até mais.

**Mateus Alcova:** pessoal.

**Vinicius Rodrigues:** M.

  
  

### **A transcrição foi encerrada após 00:27:51**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
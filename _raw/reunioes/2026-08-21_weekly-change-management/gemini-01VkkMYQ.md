# **ð Observações**  

 ago. 21, 2026

## **Weekly - \[Change Management\]**

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Jefferson Schwantes](mailto:jefferson.schwantes@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br)

Anexos [Weekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=ZGZ0dXRmZG1yNGlpb3VrOXVzNzlscjJlOHJfMjAyNjA4MjBUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?usp=drive_web&tab=t.qo0n3z70prfz) 

  
  

### **Resumo**

Reunião abordou matrizes de aprovação, delegação via automação e estratégias para planos de rollback de banco dados.  
  
**Ajustes na matriz aprovação**  
Foi definida a alteração na matriz para permitir validação com apenas 1 aprovador. O novo formato considerará o tamanho do grupo na tribo.  
  
**Automação via ferramenta N8N**  
Decidiu-se priorizar uma versão simples para a delegação de aprovadores. O processo exigirá obrigatoriamente a aprovação do gestor da pessoa delegante.  
  
**Estratégias para plano rollback**  
A utilização de inteligência artificial foi validada para automatizar a reversão de migrações de banco de dados. A abordagem visa unificar a gestão de rollback.

  
  

### **Próximas etapas**

  - \[Rodrigo Silva De Carvalho\] Validar Matriz Aprovação: Validar a nova regra e conferir como o time técnico realiza essa validação.
  - \[Julia Campos Torres Lage\] Definir Repositório Benefícios: Obter do Leandro as informações necessárias para definir o repositório do time de benefícios.
  - \[Julia Campos Torres Lage\] Agendar Delegação: Agendar um encontro com Foundation e Ariel para discutir a automação de delegação de aprovadores.
  - \[Julia Campos Torres Lage\] Atualizar Fluxo Delegação: Adicionar a etapa de aprovação de gestão ao fluxo de delegação no N8N.
  - \[Julia Campos Torres Lage\] Agendar Rollback e RBAC: Agendar uma reunião com Aurélio, Daniel Gonçalves e outros membros relevantes para discutir os problemas de plano de rollback e RBAC.
  - \[Rodrigo Silva De Carvalho\] Alinhar com Manoel: Conversar com Manoel antecipadamente sobre o plano de rollback para alinhar expectativas antes da reunião geral.

  
  

### **Detalhes**

  - **Status da Matriz de Aprovação**: Julia Campos Torres Lage e Rodrigo Silva De Carvalho discutiram a alteração na matriz de aprovação para permitir que a validação mínima seja de apenas um aprovador em vez de dois. O ticket, atendido por Giovana e Antônio, já foi encaminhado para que a validação considere o tamanho do grupo na tribo. Rodrigo Silva De Carvalho se comprometeu a validar internamente essa implementação técnica para garantir que a regra de um aprovador funcione conforme o esperado ([00:00:01](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.6z4x7q6onjkq)).
  - **Fluxo do Time de Benefícios**: A criação do fluxo para o time de benefícios depende do recebimento de informações solicitadas a Leandro, que ainda não foram entregues. Julia Campos Torres Lage mencionou que a pendência está sendo acompanhada e que será necessário estabelecer um prazo limite para o recebimento dessas informações, visando evitar atrasos contínuos no processo ([00:06:18](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.rvkq1lr5zs4d)).
  - **Proposta de Delegação de Aprovadores via N8N**: Julia Campos Torres Lage apresentou uma proposta para utilizar o N8N na automação de delegações temporárias de aprovadores. O fluxo planejado inclui o preenchimento de um formulário pelo usuário, a definição de uma data limite, e a inclusão automática no grupo do GitHub, com revogação automatizada ao final do período. Rodrigo Silva De Carvalho pontuou que o processo deve obrigatoriamente incluir uma etapa de aprovação pelo gestor da pessoa que está delegando ([00:07:15](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.iuu2lnkngqs3)).
  - **Complexidade e Escopo da Delegação**: Foi debatida a complexidade da ferramenta, analisando se a delegação deveria ser granular (por organização) ou uma solução simplificada (delegar todas as aprovações) para a primeira versão. Apesar de existir uma desconfiança interna sobre o uso do N8N em comparação com outras soluções, Rodrigo Silva De Carvalho confirmou que a ferramenta é eficiente para fluxos de comando e controle que não exigem decisões complexas de inteligência artificial. Ficou decidido priorizar uma versão simples para o lançamento inicial ([00:10:51](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.9h19zlqmhbv3)).
  - **Desafios do Plano de Rollback Customizado**: O problema dos planos de RBAC customizados, que permitem variações na escrita, foi identificado como um ponto crítico para a automação. Julia Campos Torres Lage sugeriu a padronização do preenchimento, enquanto Rodrigo Silva De Carvalho propôs o uso do Harness e de inteligência artificial para quebrar grandes pedidos de alteração em estruturas menores, facilitando a geração automática de scripts de rollback ([00:15:58](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.azj52oxj9rsu)).
  - **Alinhamento sobre Rollback de Aplicação e Banco de Dados**: A discussão clarificou que o rollback da aplicação pode ser gerenciado pelo retorno à versão do hash anterior, mas que o desafio reside especificamente nas migrações de estrutura de banco de dados. A proposta de utilizar a IA no Harness visa garantir a reversão correta, possivelmente eliminando a necessidade de planos manuais separados, desde que o script de reversão seja estabelecido dentro do pedido de alteração ([00:19:54](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.fc0celex5ah)).
  - **Planejamento de Reuniões Estratégicas**: Para avançar nos temas de delegação e rollback, Julia Campos Torres Lage organizará reuniões com o time de Foundation, Ariel, Daniel Gonçalves, Manoel e Evandro. O objetivo é apresentar o problema de forma unificada para evitar soluções fragmentadas e garantir que Rodrigo Silva De Carvalho possa apoiar nas decisões técnicas necessárias ([00:23:21](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.xqf2584ggsex)).
  - **Validação de Acesso ao Workflow**: A reunião foi concluída após uma verificação técnica do acesso de Rodrigo Silva De Carvalho ao fluxo desenhado no N8N. Após uma atualização na página, Rodrigo Silva De Carvalho conseguiu visualizar o esboço compartilhado, permitindo que a análise técnica detalhada prossiga conforme planejado ([00:25:25](https://docs.google.com/document/d/1C6SjNQKeQtQT-aAXdrrVEpOVmCVBAJo0u5Q01VkkMYQ/edit?ouid=108913238464406425154#heading=h.iq01lj1kxtdm)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=oXL366GoQaO2M8ocBJUQDxIROBEBMgUIigIgABgFCA&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 21, 2026

## **Weekly - \[Change Management\] - Transcrição**

### **00:00:01**

  

**Rodrigo Silva De Carvalho:** Olá,

**Julia Campos Torres Lage:** E Rodrigo, bom dia.

**Rodrigo Silva De Carvalho:** bem.

**Julia Campos Torres Lage:** Bom dia. Tudo bem?

**Rodrigo Silva De Carvalho:** Tudo bom? E você?

**Julia Campos Torres Lage:** Tô bem. Tá gripado ainda.

**Rodrigo Silva De Carvalho:** Fiquei gripada. E agora é garganta, sei lá. Que que tá acontecendo.

**Julia Campos Torres Lage:** Vai fazer um mês que tiver gripado

**Rodrigo Silva De Carvalho:** É tipo isso.

**Julia Campos Torres Lage:** já.

**Rodrigo Silva De Carvalho:** Nossa,

**Julia Campos Torres Lage:** É.

**Rodrigo Silva De Carvalho:** São Paulo,

**Julia Campos Torres Lage:** Ou eu não sei se a gente vai.

**Rodrigo Silva De Carvalho:** né?

**Julia Campos Torres Lage:** Tem mais alguém hoje? Mas eu acho que talvez não. Então,

**Rodrigo Silva De Carvalho:** Acho que a gente pode começar

**Julia Campos Torres Lage:** eh, eu ia te perguntar porque eu vi que você não conseguiu semana passada até te mandei lá pra gente fazer a cinco,

**Rodrigo Silva De Carvalho:** aqui.

**Julia Campos Torres Lage:** mas eu imaginei que não ia dar para resolver muita coisa, porque assim, é muita informação para tratar, abrir chat. Aí eu ia te perguntar se você chegou a ler o que eu te respondi lá,

**Rodrigo Silva De Carvalho:** por cima, mas eu não acessei os

  
  

### **00:01:02**

  

**Julia Campos Torres Lage:** tá? Também não tinha nada muito técnico no material,

**Rodrigo Silva De Carvalho:** materiais.

**Julia Campos Torres Lage:** não. Era só explicando assim que que acontece. Eh, a parte da matriz de aprovação para gente igualar a um, eh, já foi até atendido. Eu te marquei algum chat que me marcaram pedindo para testar, mas aí depois eu perdi o chat, eu consegui achar. E só que aí a, deixa eu ver o nome dela aqui, a menina que atendeu meu ticket, Giovana, ela depois encerrou. A Giovana, ela depois encerrou o t\*\*. Então, eu acredito que alguém já tenha feito algum PR que validou a a matriz, mas aí o que que eles fizeram? Eles corrigiram pra gente ter ali pelo menos só par, mas pelo que eu entendi, a validação, ela faz uma validação de quantas pessoas têm naquela tribo, tipo, ela não considera o número um exatamente, entendeu?

**Rodrigo Silva De Carvalho:** Entendi.

**Julia Campos Torres Lage:** Aí ficou melhor.

**Rodrigo Silva De Carvalho:** Mas tem uma validação mínima do tipo,

**Julia Campos Torres Lage:** Mas de é aí vai

**Rodrigo Silva De Carvalho:** se tiver só duas pessoas, mas como que vocês vão validar isso?

**Julia Campos Torres Lage:** considerar um só.

  
  

### **00:02:07**

  

**Julia Campos Torres Lage:** Então eu Pois é, eu não consigo acessar para testar, mas no na tarefa no board eu vou te mandar aqui que eles criaram uma tarefa deles lá que aqui, ó. Hum. Te mandar. Acho que eu tenho que te adicionar como participante. Vê se você consegue acessar.

**Rodrigo Silva De Carvalho:** Consigo.

**Julia Campos Torres Lage:** Boa. Aqui o que eu pedi foi para reduzir para um, tá? Aí na explicação, no tudo deles aqui, eles colocam Claro que era que eles queriam fazer de uma forma em que fosse validado quantas pessoas tinham naquela tribo para considerar o menor número possível. Mas eu não consigo assim, eu não tenho como testar, não não consigo ver exatamente como foi feito. E aí se você conseguir depois com os meninos só entrar no detalhe que aí se tiver que fazer algum ajuste, alguma correção, aí a gente pode pedir o pessoal lá. Quem cuidou foi a Giovana e o

**Rodrigo Silva De Carvalho:** Tá bom. Eu vou pedir para validarem aqui,

**Julia Campos Torres Lage:** Antônio.

**Rodrigo Silva De Carvalho:** mas eu eu seria importante a gente ler o card para entender como é que eles validam isso.

**Julia Campos Torres Lage:** Aqui pelo que eu vi, ele tava assim, ó. O validador ia consultar o tamanho do pool de aprovadores elegíveis da tribo via get user by team ou equivalente aplicar regra configurável do mínimo exigido.

  
  

### **00:03:53**

  

**Julia Campos Torres Lage:** Assim menos do que um não tem como, né? Que senão eles não aprovar não teriam como ter um aprovador de par. Então no mínimo um.

**Rodrigo Silva De Carvalho:** Bom, então beleza. Eu vou pedir para validarem aqui porque tava

**Julia Campos Torres Lage:** Boa. Eh,

**Rodrigo Silva De Carvalho:** exigindo dois pares,

**Julia Campos Torres Lage:** aí do isso aí.

**Rodrigo Silva De Carvalho:** né? Esse era o

**Julia Campos Torres Lage:** Detalhe, eu pedi essa alteração para que for não não planejada e

**Rodrigo Silva De Carvalho:** ponto.

**Julia Campos Torres Lage:** planejada. A emergencial continua da mesma forma porque aí é para aprovação gerencial.

**Rodrigo Silva De Carvalho:** Quando que foi

**Julia Campos Torres Lage:** Boom, ele foi atendido.

**Rodrigo Silva De Carvalho:** atendido?

**Julia Campos Torres Lage:** do acho que há quatro dias foi atendido tipo terça-feira, segunda-feira. É, foi

**Rodrigo Silva De Carvalho:** Так.

**Julia Campos Torres Lage:** terça-feira.

**Rodrigo Silva De Carvalho:** Eu pedi aqui, quando eles me derem uma devolutiva, Eu aviso

**Julia Campos Torres Lage:** Beleza,

**Rodrigo Silva De Carvalho:** vocês.

**Julia Campos Torres Lage:** combinando. até me perdoa porque eu te marquei na mensagem que me pediram para testar, mas eu tava com tanto tema de ar essa semana que aí eu me perdi também, não te mandei no privado.

  
  

### **00:06:18**

  

**Rodrigo Silva De Carvalho:** Tá. É

**Julia Campos Torres Lage:** É beleza. de fazer o fluxo para time de benefícios.

**Rodrigo Silva De Carvalho:** das

**Julia Campos Torres Lage:** Eu até mandei mensagem hoje pro Leandro que eu tô esperando ele me devolver com as informações que eu pedi ele pra gente entender qual que vai ser o repositório lá. E tudo ele na semana passada tinha me falado que a Lu tinha pedido um levantamento que tinha mais ou menos a ver com o que a gente ia precisar mesmo. Só que aí ele só não me devolveu assim se eles fizeram o levantamento ou como que tá, tá? Então,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** tô esperando o retorno

**Rodrigo Silva De Carvalho:** É,

**Julia Campos Torres Lage:** dele.

**Rodrigo Silva De Carvalho:** assim como todas as outras áreas que tem uma correria absurda, ser importante determinar um deadline assim,

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** porque senão não vai

**Julia Campos Torres Lage:** É, então eu mandei hoje perguntando aí,

**Rodrigo Silva De Carvalho:** acontecer.

**Julia Campos Torres Lage:** a depender do que ele me responder, aí eu tento fechar uma mandata com ele assim, quando você acha que é possível você me dá essas informações, sabe? Porque aí não fica a semana,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** toda semana tentando cobrar também.

  
  

### **00:07:15**

  

**Rodrigo Silva De Carvalho:** Tá bom.

**Julia Campos Torres Lage:** Fechou?

**Rodrigo Silva De Carvalho:** sobre o item dois de delegação de aprovador. Aqui tem uma proposta que tá no documento que você falou

**Julia Campos Torres Lage:** É, posso te explicar? Eh, que que acontece?

**Rodrigo Silva De Carvalho:** isso.

**Julia Campos Torres Lage:** Eu tava vendo e aí claramente não sou técnica no assunto, mas uma possibilidade que a gente tem é fazer um fluxo de delegação automático usando o N8N. E não sei,

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** mas posso estressar se daria para usar o Cloud Code, tá? Mas usando N8N, dá para fazer da seguinte forma, a pessoa solicita. Aí a gente pode escolher ou um formulário do próprio Nutn fica válido. Aí a pessoa vai preencher, por exemplo, você vai lá, preenche o que que você quer. Aí no formulário você vai colocar quem que você quer que a quem você quer delegar e colocar uma data limite. Com isso, ele faz a validação. Aí ele vai no GitHub e adiciona essa pessoa num grupo que a gente vai ter tipo a eh sei lá, delegações temporárias. Aí ele vai deixar o acesso lá por determinado tempo.

  
  

### **00:08:13**

  

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** Quando passar, quando chegar a data que esse acesso ele consegue fazer uma revogação automatizada também. Aí a gente teria, eu tenho uma visualização desse curso, ver aqui, ó, ele ficaria assim. Beleza. Aqui tá bem simples, mas é só para entender a ideia que seria, né? Ele faz, você tem a solicitação de aprovação, a gente poderia ter pelo Gira, caso a gente queira ter toda essa documentação que a gente tá trabalhando de auditoria, enfim. Yeah. dá para fazer pelo Gira. E aí através da solicitação, ele faz um apeamento de qual grupo lá que ele vai adicionar essa pessoa e qual que é a vigência dessa delegação. Ele registra essa solicitação e inclui dentro do time do GitHub. Beleza? Aí ele vai notificar, por exemplo, para você falando assim, eh, para você ir pra pessoa, né? Eu entendo. Terei falar, seu Rodrigo, aqui se a delegação foi feita, a partir de tal data vai para fulano e aí informar o fulano também dentro do Slack que ele tá como aprovador nesse período, tá? Eh, acho que a gente pode ter alguma etapa aqui que não veio exatamente sem esse fluxo, mas tipo de aprovação, né?

  
  

### **00:09:40**

  

**Julia Campos Torres Lage:** Assim, o Rodrigo vai pedir, alguém tem que validar que realmente o Rodrigo pode incluir essa pessoa lá e etc.

**Rodrigo Silva De Carvalho:** É o gestor, né? Tem que ser sempre a pistol da

**Julia Campos Torres Lage:** É o Gestão, porque aqui não entrou uma aprovação. Agora que eu me dei conta disso.

**Rodrigo Silva De Carvalho:** pessoa.

**Julia Campos Torres Lage:** E para revogação ele utilizaria como base a data que você colocou ali de limite, passando essa data, ele remove e aí é feito uma uma notificação também no Slack informando que foi feita essa remoção.

**Rodrigo Silva De Carvalho:** Угуm.

**Julia Campos Torres Lage:** Eh, paraa aprovação, entendo. Paraa delegação, né, solicitação, entendo tem que ter aprovação. da revogação, eu não sei se precisaria, porque se ele considerar a data de limite já tem um um período definido. Aí aqui eu entendo que a gente cobre a preocupação que a gente tinha de ter alguma coisa manual, depender de alguém fazer e a gente cobre o ponto de a pessoa ter eternamente ali um acesso, porque ele consegue usar o o tempo limite ali, tá?

**Rodrigo Silva De Carvalho:** É, para mim tá ótimo. Agora, se a gente vai usar o N8N ou se a gente vai usar outra solução.

  
  

### **00:10:51**

  

**Rodrigo Silva De Carvalho:** Eh, você chegou a conversar com com o Ariel ou com o time de R,

**Julia Campos Torres Lage:** Não cheguei não,

**Rodrigo Silva De Carvalho:** com o Zannon, não sei, chegou a falar com

**Julia Campos Torres Lage:** não cheguei. Eu montei esse fluxo visual hoje,

**Rodrigo Silva De Carvalho:** ele.

**Julia Campos Torres Lage:** na verdade, que eu tinha compartilhado documento só explicando mesmo.

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** Aí, eh, não cheguei porque eu queria ver primeiro com você se você achava que tinha algum ponto em aberto que aí eu vou acrescentar nesse fluxo também a parte da aprovação. Aí eu acho que aí eu já conversei com o Mateus, ali com o Mateus, que a minha expectativa era essa, assim, bater com você primeiro e tal, e aí a gente puxar com foundation e o Ariel para entender as integrações dele, mas e também o formulário, se a gente definir que vai ser mesmo pelo giro, eu acho que tinha que ser pelo giro por questão de auditoria, assim, a gente centraliza tudo de e aí a

**Rodrigo Silva De Carvalho:** Também acho. Só tem um ponto que não necessariamente precisa ser numa V1, mas só pra gente avaliar se vai gerar complexidade ou não.

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** É o cenário mais simples.

  
  

### **00:11:55**

  

**Rodrigo Silva De Carvalho:** é o meu el.

**Julia Campos Torres Lage:** M.

**Rodrigo Silva De Carvalho:** Ele vai lá e coloca um outro EL para provar todas as RMs dele. Esse é o mais simples.

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** E aí eu tô com o cenário hipotético de que a gente rola autor Gemmude para toda a estrutura. Então ele vai aprovar só da SCD,

**Julia Campos Torres Lage:** tá,

**Rodrigo Silva De Carvalho:** mas vai aprovar outros também, porque a gente já tá num fluxo de gemmude. Esse seria o caminho mais simples.

**Julia Campos Torres Lage:** tá.

**Rodrigo Silva De Carvalho:** Vai dar a data, vai expirar e a a aprovação vai voltar pro L anterior. Mas pode existir a possibilidade de na SCD eu vou dar pro meu para aprovar. o contrário. Eh, pós originação eu vou dar pro meu par aprovar porque tem menos complexidade,

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** dá para ele aprovar e seguir. Mas SCD eu vou colocar pro meu líder aí. Coloca para mim, por

**Julia Campos Torres Lage:** tá. Tá.

**Rodrigo Silva De Carvalho:** exemplo,

**Julia Campos Torres Lage:** É pensar no contexto de ter como ter essa delegação, mas pensando na org que a pessoa pode selecionar duas pessoas diferentes para cada org,

  
  

### **00:12:53**

  

**Rodrigo Silva De Carvalho:** é no é além de duas pessoas ou o os grupos,

**Julia Campos Torres Lage:** uma pessoa diferente.

**Rodrigo Silva De Carvalho:** né, de aprovação.

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** Eu não sei,

**Julia Campos Torres Lage:** tá.

**Rodrigo Silva De Carvalho:** eu não me lembro exatamente porque a gente só fez para scd, mas por exemplo, quando a gente for rola paraa pós-originação, que é fintec, qual vai ser o grupo que a pessoa vai estar de aprovadores?

**Julia Campos Torres Lage:** É, aqui ele tá eh eu não cheguei nessa granularidade de fato, mas aqui ele tá considerando que a gente teria um grupo eh delegações temporárias, algum grupo que a gente nomear, e esse grupo, especificamente a automação vai colocar e remover. E aí esse grupo tem que ter a permissões que a gente tem dos outros demais. Por quê?

**Rodrigo Silva De Carvalho:** No.

**Julia Campos Torres Lage:** que eu considerei essa uma boa opção, porque senão a gente vai ter uma automação mexendo dentro do grupo original, tipo assim, mas de aprovação. E aí eu acho que é um risco, sei lá, se algum momento der algum problema e a remover todo mundo lá, a gente vai ter uma dor de cabeça enorme. Então aqui ele tá considerando um grupo especificamente para olhar paraa delegação, tá?

  
  

### **00:13:59**

  

**Julia Campos Torres Lage:** E aí a gente teria, por exemplo, nesse cenário seu, a gente teria que replicar todos os grupos mesmo de de que existe de aprovação e cada grupo ter ali o seu delegação

**Rodrigo Silva De Carvalho:** É que aí seria o seguinte, né?

**Julia Campos Torres Lage:** XPTO.

**Rodrigo Silva De Carvalho:** você cria um grupo delegação. Aí dentro desse grupo você vai incluir, por exemplo, o L P que vai aprovar e aí você vai falar que ele vai aprovar o do grupo de aprovadores da SCD.

**Julia Campos Torres Lage:** Eh, não, eu entendi, eu entendi essa lógica. Eu acho que segregando nesse contexto de você conseguir colocar uma pessoa para SD e uma para FTEC, eu tenho que pensar como que a gente conseguiria validar isso, mas eu acredito que tem alguma forma, tá? Eh, eu tava

**Rodrigo Silva De Carvalho:** É, eu acho que sim também, mas foi o que eu falei,

**Julia Campos Torres Lage:** vendo

**Rodrigo Silva De Carvalho:** tá? Se for gerar muita complexidade no começo, acho que a gente pode trabalhar com,

**Julia Campos Torres Lage:** só com uma pessoa.

**Rodrigo Silva De Carvalho:** vou delegar, tô delegando todas as aprovações que eu tenho acesso para uma outra pessoa.

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** Acho que funciona numa primeira versão.

**Julia Campos Torres Lage:** tá.

  
  

### **00:14:59**

  

**Rodrigo Silva De Carvalho:** Mas se a gente conseguir granularizar,

**Julia Campos Torres Lage:** Tá,

**Rodrigo Silva De Carvalho:** melhor

**Julia Campos Torres Lage:** tá. Não,

**Rodrigo Silva De Carvalho:** ainda.

**Julia Campos Torres Lage:** eu eu vou ver o que é possível de planalidade ou não e aí a gente já leva pro pro papo com o pessoal.

**Rodrigo Silva De Carvalho:** Tá

**Julia Campos Torres Lage:** Eh,

**Rodrigo Silva De Carvalho:** bom.

**Julia Campos Torres Lage:** tá. E aí, beleza? Então, de aprovação, a solução alternativa que eu achei foi essa, tá? Mas eh igual eu te disse, não tem conhecimentos técnicos para saber se essas entregações realmente funcionam no nosso ambiente. É tudo uma possibilidade,

**Rodrigo Silva De Carvalho:** É o o N8N ele funciona.

**Julia Campos Torres Lage:** mas eu sinto que tem umas o pessoal tem uma resistência.

**Rodrigo Silva De Carvalho:** Eh, há uma certa desconfiança com o uso dele também.

**Julia Campos Torres Lage:** É, eu algumas vezes que eu mencionei de usar ele, as pessoas não, mas não dá para fazer pelo cloud co assim por tá um pouco

**Rodrigo Silva De Carvalho:** É, é que são propostas diferentes, né?

**Julia Campos Torres Lage:** chateado.

**Rodrigo Silva De Carvalho:** O o N8N não é IA, é um RPA que funciona muito bem para muitas coisas.

**Julia Campos Torres Lage:** Uhum.

  
  

### **00:15:58**

  

**Rodrigo Silva De Carvalho:** Esse não é um fluxo que precisa ficar tomando decisão, por exemplo. Então não sei se precisaria do CLU

**Julia Campos Torres Lage:** É,

**Rodrigo Silva De Carvalho:** aqui.

**Julia Campos Torres Lage:** ele é mais eh ele é mais assim, tá dito, tá aqui faça. É bem comando controle,

**Rodrigo Silva De Carvalho:** É isso.

**Julia Campos Torres Lage:** né? Beleza, então.

**Rodrigo Silva De Carvalho:** Acho que vai entrar no plano de rollback aqui então.

**Julia Campos Torres Lage:** Ótimo. Pois é. Aí o plano de Robec ele é bem complexo pra gente resolver esse

**Rodrigo Silva De Carvalho:** customizado.

**Julia Campos Torres Lage:** problema. aqui nem tenho nada visual sobre ele, tá? Eu realmente trouxe assim por escrito que que eu primeiro problema que a gente tem é que ele é aquela questão da gente não ter é tipo assim, né? Cada um pode ir lá no plano customizado e escrever as palavras que quiser e definir um plano de Robert. Esse é o primeiro ponto. Então, pra gente conseguir ter sobre o que a pessoa vai colocar ali, uma alternativa é a gente colocar lá dentro do campo de do plano customizado, onde a pessoa vai descrever, talvez um script padrão assim do que que a pessoa vai preencher ali dentro, que a gente consegue reduzir a a diferenciação entre um plano e outro que as pessoas vão definir.

  
  

### **00:17:14**

  

**Julia Campos Torres Lage:** E aí lá na frente pode ser que isso ajude a gente a conseguir automatizar ou trazer aquela parte de eh restaurar a última versão eh mais real. Isso ajude também, porque a gente vai ter um padrão de escrita de todos os planos de RBEC, ainda que ele seja customizado, entendeu? É isso que tá falando ali na parte do problema um. Eh, mas não sei o quanto isso, eh, preocupações minhas, não sei o quanto isso gera uma dificuldade dentro do processo, eh, tipo assim, gera impacto, enfim, para o processo de Gestão de Mudanças, tá? de verdade não sei.

**Rodrigo Silva De Carvalho:** Eu O,

**Julia Campos Torres Lage:** Угу.

**Rodrigo Silva De Carvalho:** eu acho que vale a pena você bater um papo com Aurélio, eh, e o time de AI Factor, por conta daquela implementação que fizeram recentemente no Harness, que ele quebra em stacks diferente um PR só. Então, resumindo, ele pega um PR grandão e ele quebra em vários.

**Julia Campos Torres Lage:** Ah, eu vi alguma coisa disso

**Rodrigo Silva De Carvalho:** E pode ser que um desses seja o plano de RBA customizado,

**Julia Campos Torres Lage:** mesmo.

**Rodrigo Silva De Carvalho:** a própria IA possa criar. Então, se eu tô alterando o banco, ela já entende que o plano de RBAC dela é criar um script de migration de reversão disso.

  
  

### **00:18:41**

  

**Julia Campos Torres Lage:** Tá beleza.

**Rodrigo Silva De Carvalho:** Porque se a gente for deixar o plano de rollback na mão do engenheiro, não vai rolar.

**Julia Campos Torres Lage:** É, entendi. É a gente usar IA para conseguir trazer a informação que a gente precisa como hallback, que em algum momento ele vai ter descrito, mas não necessariamente pedir para que ele faça da forma que a gente precisa. Tá, entendi. Beleza, eu vou bater um

**Rodrigo Silva De Carvalho:** E aí isso naturalmente vai promover a obrigatoriedade do uso do

**Julia Campos Torres Lage:** papo

**Rodrigo Silva De Carvalho:** Harness,

**Julia Campos Torres Lage:** tá ótimo.

**Rodrigo Silva De Carvalho:** que é o que a gente quer também.

**Julia Campos Torres Lage:** Beleza. Eu vou agendar um papo com eles para entender isso melhor. parte de do nosso problema dois, que eu acho que é o nosso maior problema, eu confesso que assim, eu trouxe o esboço do que eu, inclusive com o cláud conseguir chegar no mais próximo possível, considerando o nosso ambiente, porque assim, se eu fosse só pedir uma solução, eu ia trazer, eu eu vi n soluções de mercados maravilhosas, mas não é o contexto da Creditas, entendeu? Então eu trabalhei, fiz com que ele entendesse o nosso momento atual para ele trazer o que fosse possibilidade.

  
  

### **00:19:54**

  

**Julia Campos Torres Lage:** Ele não enxerga uma coisa assim eh que não seja possibilidades. Por exemplo, ele falou:"Ah, sempre que possível você desenhar a mudança com um plano de, mas beleza, se é boa prática e contar que as pessoas vão fazer a boa prática, é contar com nada". Então, eh, eu não cheguei em uma, sei lá, uma solução de fato assim, isso que resolve o nosso problema, tá? Porque para mim é o maior, é o nosso maior problema, né, que a gente vai ter que quebrar a cabeça um pouco mais para descobrir. Por exemplo, a parte de deploy de blue green aqui, eu acredito que a gente já tem, que eu já vi você comentando algumas vezes, eu não sei se a gente já faz para tudo, mas a gente já tem, por exemplo, e ainda assim a gente esbarra nesse problema, entendeu?

**Rodrigo Silva De Carvalho:** Mas eu acho que os dois problemas aqui a gente consegue resolver eh nesse aspecto, aproveitando ali a chance do Harne. para ele entender qual é o plano de Hback que ele vai promover para aquela PR que tá subindo.

**Julia Campos Torres Lage:** Tá, tá beleza.

**Rodrigo Silva De Carvalho:** Yeah.

**Julia Campos Torres Lage:** É, se der para usar e ele resolver os dois,

**Rodrigo Silva De Carvalho:** Entende?

  
  

### **00:21:02**

  

**Julia Campos Torres Lage:** excelente. A gente vai ter uma ferramenta, uma solução só,

**Rodrigo Silva De Carvalho:** Talvez nem precise ter dois planos de rollback,

**Julia Campos Torres Lage:** né?

**Rodrigo Silva De Carvalho:** talvez seja um só.

**Julia Campos Torres Lage:** É.

**Rodrigo Silva De Carvalho:** O plano de rollback vai tá estabelecido dentro do PR de alguma maneira. A gente precisa pensar como, nem que seja um prompt que ele vai escrever no hobbackpl. MD e aí quando ele for fazer o revert, ele vai ler aquele script e ele vai fazer o revert.

**Julia Campos Torres Lage:** E aí é como que ele vai garantir que a pessoa vai tá que ele vai est fazendo hback exatamente da última versão que foi feito e aí a gente ainda teria

**Rodrigo Silva De Carvalho:** Aí é aquela questão do é aquela questão do hash que a gente falou.

**Julia Campos Torres Lage:** esse problema. É,

**Rodrigo Silva De Carvalho:** Entendeu?

**Julia Campos Torres Lage:** é, a gente resolveria um problema, a gente ainda poderia esbarrar nesse nessa questão do rest,

**Rodrigo Silva De Carvalho:** Não,

**Julia Campos Torres Lage:** né?

**Rodrigo Silva De Carvalho:** do R é para garantir que ele só vai dar rollback da aplicação daquilo que ele subiu. A nossa dificuldade com o customizado não é de aplicação, é de banco de dados,

**Julia Campos Torres Lage:** Ah, tá. Eu que misturei as coisas.

  
  

### **00:22:08**

  

**Rodrigo Silva De Carvalho:** entendeu? Então, se ele garantir que vai voltar pro estado anterior daquele hash, a aplicação já vai voltar pro estado anterior, não tem como ele colocar nada meio, né? E aí a única coisa que vai pro Rob Plan,

**Julia Campos Torres Lage:** Tá.

**Rodrigo Silva De Carvalho:** que não estava previsto só voltar a branch anterior da aplicação é o script de de é o migration, que ele dá rback na estrutura de banco,

**Julia Campos Torres Lage:** Entendi.

**Rodrigo Silva De Carvalho:** né?

**Julia Campos Torres Lage:** Beleza. Tá, eu vou tentar essa semana, eh, né, a partir de segunda, eu tento um papo com eles, então, para falar sobre esses temas. Eh, vou vou não sei você quer e é imprescindível sua participação porque a sua agenda assim eu confesso que acho que é uma das agendas mais difíceis da créditos é a sua. Aí de uma vez que eu falou:"Nossa, marcar um papo com Rodrigo eu acho que é um evento

**Rodrigo Silva De Carvalho:** Não, mas é que tem tem agenda que eu consigo priorizar.

**Julia Campos Torres Lage:** porque

**Rodrigo Silva De Carvalho:** Então, quando você conseguir as pessoas, me avisa que aí eu dou um jeito.

**Julia Campos Torres Lage:** tá tá porque eu acho que é importante você participar desse papo porque

**Rodrigo Silva De Carvalho:** Sim.

**Julia Campos Torres Lage:** às vezes tem algo que tecnicamente falando eu não consiga responder para eles.

  
  

### **00:23:21**

  

**Julia Campos Torres Lage:** Mas beleza. E aí então são dois agentos. Vou puxar a agenda para ver com o Foundation e com o Ariel sobre a parte da delegação e ver o que a gente segue. E a agenda com o Aurélio e o e o e quem que você falou mesmo que agora fugiu lá,

**Rodrigo Silva De Carvalho:** É o o cara que o cara que toca do lado de Lauel é o Daniel Gonçalves.

**Julia Campos Torres Lage:** tá?

**Rodrigo Silva De Carvalho:** Aí eu acho que ele vai trazer mais gente, né? Ele deve trazer talvez o Manoel que tá lá agora também e o e o Evandro.

**Julia Campos Torres Lage:** Tá, tá bom.

**Rodrigo Silva De Carvalho:** Seria importante que a gente tivesse esse fórum para poder passar o problema todo, para não ficar picado, para eles pensarem numa solução. E mesmo que isso não entre agora,

**Julia Campos Torres Lage:** Uhum.

**Rodrigo Silva De Carvalho:** não tem problema, mas a gente tem uma expectativa pelo menos, porque a gente não fica trabalhando em possibilidades paralelas,

**Julia Campos Torres Lage:** Sim,

**Rodrigo Silva De Carvalho:** sabe?

**Julia Campos Torres Lage:** com certeza. É mesmo, eu vou tentar aqui, mesmo que não entre todos, eu vou tentar colocá-los na agenda, porque a gente grava e, enfim, todo mundo vai ter acesso à mesma informação que foi discutido,

  
  

### **00:24:26**

  

**Rodrigo Silva De Carvalho:** É, os fundamentais que precisam participar,

**Julia Campos Torres Lage:** mas

**Rodrigo Silva De Carvalho:** o Aurélio,

**Julia Campos Torres Lage:** tá,

**Rodrigo Silva De Carvalho:** que na maioria das vezes acaba tomando as decisões, e o Daniel Gonçalves para levar o tema para EI Factor.

**Julia Campos Torres Lage:** tá, tá

**Rodrigo Silva De Carvalho:** Se o Evan, o Manuel consigo convencer ele a entrar também.

**Julia Campos Torres Lage:** bom,

**Rodrigo Silva De Carvalho:** Eu adianto o assunto com ele porque o Manuel tá na minha gestão e aí ele de repente ele já chega até com uma solução lá.

**Julia Campos Torres Lage:** tá?

**Rodrigo Silva De Carvalho:** Enfim, vou vou conversar com

**Julia Campos Torres Lage:** Tá, tá bom. Beleza.

**Rodrigo Silva De Carvalho:** ele.

**Julia Campos Torres Lage:** Eh, por enquanto vamos trabalhar nesses nessas duas questões, né, de melhoria e aí a gente conseguindo fechar uma delas e a gente pensa em algo, alguma outra que tem necessidade da gente já.

**Rodrigo Silva De Carvalho:** Tá bom. Tem mais alguma coisa aqui? Não, né? Era o plano de problema um e problema dois.

**Julia Campos Torres Lage:** Não era essa.

**Rodrigo Silva De Carvalho:** Uhum.

**Julia Campos Torres Lage:** É, era o mesmo. Eh, beleza. Eh, e aí quando você tiver novidade sobre a questão da matriz de aprovação, você só me avisa para saber se precisar pro pessoal ajustar alguma coisa.

  
  

### **00:25:25**

  

**Rodrigo Silva De Carvalho:** Tá bom. Eu vou ler um pouco mais esse material aí também.

**Julia Campos Torres Lage:** Hum. Beleza. Mas assim,

**Rodrigo Silva De Carvalho:** Eh,

**Julia Campos Torres Lage:** isso aqui tá bem foi bem um rabisco do que

**Rodrigo Silva De Carvalho:** não, mas tá tudo bem.

**Julia Campos Torres Lage:** eu cheguei.

**Rodrigo Silva De Carvalho:** Não, mas eu digo mais da matriz de aprovação ali,

**Julia Campos Torres Lage:** OK. Ah, tá beleza.

**Rodrigo Silva De Carvalho:** eh, do, aliás,

**Julia Campos Torres Lage:** Eu vou compartilhar

**Rodrigo Silva De Carvalho:** das aprovações de P.

**Julia Campos Torres Lage:** com Deixa eu

**Rodrigo Silva De Carvalho:** Eu vou ver como é que eles fazem essa validação. Vou entender um pouco

**Julia Campos Torres Lage:** compartilhar.

**Rodrigo Silva De Carvalho:** mais.

**Julia Campos Torres Lage:** Deixa, eu vou te mandar um link, vê se você consegue acessar, porque eu não sei se você tem acesso. Como é um esboço e eu nunca mexi no N8N.

**Rodrigo Silva De Carvalho:** Hum.

**Julia Campos Torres Lage:** Não sei de você consegue visualizar.

**Rodrigo Silva De Carvalho:** Ixe, eu não tenho nem acesso.

**Julia Campos Torres Lage:** Mas ele é sem crer,

**Rodrigo Silva De Carvalho:** Você precisou pedir acesso?

**Julia Campos Torres Lage:** né? Não, ele assim sai não.

  
  

### **00:26:15**

  

**Julia Campos Torres Lage:** Coloca para logar com você sai

**Rodrigo Silva De Carvalho:** Ah, dá para entrar com SSO. Deixa eu

**Julia Campos Torres Lage:** não.

**Rodrigo Silva De Carvalho:** ver.

**Julia Campos Torres Lage:** E descobri quando eu caí nessa mesma tela, eu falei:"Gente, mas eu nem tenho acesso". Daí eu falei:"Ah, vai K e ah,

**Rodrigo Silva De Carvalho:** You need access.

**Julia Campos Torres Lage:** então deve ter, eu vou ver como que eu compo aqui que dá para você compartilhar. Eu vou ver

**Rodrigo Silva De Carvalho:** É porque ele logou, mas tá falando que eu não tenho acesso a esse workflow.

**Julia Campos Torres Lage:** como

**Rodrigo Silva De Carvalho:** Contou o link com você e peça acesso.

**Julia Campos Torres Lage:** o edito. M. Aqui, ó. Agora você vai perceber. Tá, atualizei agora. Vai.

**Rodrigo Silva De Carvalho:** cheque. Não, não,

**Julia Campos Torres Lage:** Ah,

**Rodrigo Silva De Carvalho:** pelo menos.

**Julia Campos Torres Lage:** é possível. É. Hum. Para que não tá publicado?

**Rodrigo Silva De Carvalho:** Engraçado que ele aparece. Ah, agora apareceu.

**Julia Campos Torres Lage:** Ah,

**Rodrigo Silva De Carvalho:** Eu precisei sair da página e voltar.

  
  

### **00:27:29**

  

**Julia Campos Torres Lage:** então demora um pouco. Beleza. Aí eu vou mexer para só acrescentar a parte da aprovação ali no fluxo de concessão que tem que

**Rodrigo Silva De Carvalho:** Apareceu.

**Julia Campos Torres Lage:** ter, mas o esboço completo é esse aí. Aí acho que vale você dar uma analisada,

**Rodrigo Silva De Carvalho:** Tá bom.

**Julia Campos Torres Lage:** mas por hora.

**Rodrigo Silva De Carvalho:** Beleza. Então, de tiu pra gente aqui fica dá uma acelerada no time de benefícios.

**Julia Campos Torres Lage:** Leandro, pelo amor de Deus.

**Rodrigo Silva De Carvalho:** Eh, eu vou validar com o time aqui a questão da das da necessidade das aprovações. Quantos agora vou ler mais o card que foi criado e fica aguardando a sugestão de agenda para falar sobre os problemas de HBEC lá com o

**Julia Campos Torres Lage:** Tá bom,

**Rodrigo Silva De Carvalho:** time de F.

**Julia Campos Torres Lage:** beleza. Com melhor.

**Rodrigo Silva De Carvalho:** Fechou?

**Julia Campos Torres Lage:** Fechou. Obrigada, viu?

**Rodrigo Silva De Carvalho:** Imagino.

**Julia Campos Torres Lage:** Aí qualquer coisa a gente se fala.

**Rodrigo Silva De Carvalho:** Tá bom, valeu. Até mais. Tomos.

**Julia Campos Torres Lage:** Valeu, valeu, 자.

  
  

### **A transcrição foi encerrada após 00:28:39**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
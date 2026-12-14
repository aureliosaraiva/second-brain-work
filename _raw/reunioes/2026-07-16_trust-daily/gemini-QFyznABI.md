# **ð Observações**  

 jul. 16, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=ZWwyY21xZmFrM2VycmsxbzZkc3ZzdTVvajNfMjAyNjA3MTZUMTMzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?usp=drive_web&tab=t.wveksuk0y5g5) 

  
  

### **Resumo**

Reunião focada na implementação de atualizações técnicas e na avaliação de viabilidade para redirecionamento de micro frontends.  
  
**Atualizações e correções técnicas**  
A equipe concluiu correções de produção no CJ Web e adicionou enums necessários para políticas. O grupo também iniciou estudos para incluir um novo fornecedor de documentoscopia.  
  
**Viabilidade de redirecionamento técnico**  
O redirecionamento transparente de micro frontends foi considerado inviável devido a riscos de complexidade técnica e contratos de autenticação inconsistentes. Decidiu-se priorizar o uso de inner search em vez da reescrita direta.  
  
**Estratégia e próximos desafios**  
Os spikes de back-end e front-end serão executados separadamente para otimizar a entrega. A equipe também planeja implementar alertas para documentos protegidos por senha para evitar perdas de leads.

  
  

### **Próximas etapas**

  - \[Luiz Morais\] Finalizar Checkin: Concluir o rascunho do checkin e enviar a versão final.
  - \[Luiz Morais\] Analisar Código: Realizar uma análise detalhada no código do fornecedor CAP apresentado pelo Gustavo.
  - \[Luiz Morais\] Postar Release: Publicar o post de release referente à melhoria sobre o tratamento de documentos com senha.
  - \[Gustavo Akira Uekita\] Escrever Spike: Elaborar o detalhamento do Spike para a inclusão do fornecedor de documentoscopia CAP.
  - \[Gustavo Akira Uekita\] Atualizar Política: Incluir uma tarefa de política de acompanhamento no Spike para garantir a atualização dos novos cenários.
  - \[O grupo\] Priorizar Demandas: Focar na execução das três prioridades definidas: Spike de backoffice, Spike de backend para documentoscopia e Spike de frontend.

  
  

### **Detalhes**

  - **Atualização de Implantação e Correções**: Luiz Morais concluiu a subida das atualizações para produção, corrigindo problemas que envolviam sub-rotas e a tela de sucesso no CJ Web, além de ajustar erros identificados nos processos de "Rochane" e "Único" após a liberação ([00:03:49](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.3ba6z0cb4qph)). Luiz Morais também criou épicos no canal para descontinuar os micro-frontends antigos e adicionou um spike para discutir a priorização dessas demandas ([00:05:22](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.cn7b1zbgcf4w)).
  - **Adição de Enums e Novos Fornecedores**: Gustavo Akira Uekita identificou um problema na equipe 10 relacionado à falta de novos enums, especificamente "GRON policy", "approve policy" e "rejected policy", os quais foram adicionados utilizando o recurso de inner search. Gustavo Akira Uekita também iniciou um spike para incluir a CAP como um segundo fornecedor de documentoscopia, tendo compartilhado um desenho preliminar para análise da equipe antes da formalização do desenvolvimento. Além disso, Gustavo Akira Uekita está trabalhando em um spike que inclui tarefas de política de acompanhamento para evitar que políticas fiquem desatualizadas em novos cenários ([00:06:59](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.sd3d6fpcdf7)).
  - **Status de Dashboard e Documentação**: Existe um dashboard em fase de conclusão por parte de Thiago, e há solicitações de pull requests abertas referentes à documentação nos componentes "widgets" e "Trust". Gustavo Akira Uekita já revisou e comentou essas documentações, enquanto Luiz Morais planeja revisar os códigos e finalizar o rascunho do check-in oportunamente ([00:08:09](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.rygzgilmxqvv)).
  - **Priorização do Spike de Micro-frontends**: A equipe discutiu a priorização do spike para descontinuar micro-frontends legados, com Henrique Luiz Sousa sugerindo cautela e foco nas prioridades trazidas por Gui, enquanto Luiz Morais propôs investigar a viabilidade de redirecionar diretamente o micro-frontend "Trust" para o "CJ Widget" ([00:09:33](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.uqflzg8iabpm)).
  - **Desafios do Redirecionamento de Micro-frontends**: Gustavo Akira Uekita pontuou que o redirecionamento transparente de URLs para micro-frontends apresenta riscos e complexidade técnica, uma vez que consumidores de biometria e documentoscopia nos produtos de benefícios e auto equity utilizam as URLs diretamente ([00:12:27](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.pcf7mxpenxey)). Devido a potenciais inconsistências de versão e diferenças nos contratos de autenticação, o grupo concluiu que o redirecionamento transparente é inviável, sendo preferível investir em inner search ou renegociar a priorização com as equipes responsáveis ([00:13:39](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.7cj6i4wwzsc8)).
  - **Estratégia de Spikes de Back-end e Front-end**: A equipe confirmou a existência de três spikes distintos: o de solução de back-end para documentoscopia, o de ajustes no back-office e o das telas de front-end para o CJ Widget ([00:16:02](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.dhet5hg5n88y)). Eles optaram por separar a execução do back-end e do front-end por não serem interdependentes, o que permite entregar valor na gestão de documentoscopia de forma isolada. Luiz Morais mencionou, ainda, uma pendência menor no back-office referente à persistência de renda ([00:16:48](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.8c68yvsxo2vy)).
  - **Tratamento de Documentos Protegidos por Senha**: Gustavo Akira Uekita relatou que o envio de documentos protegidos por senha por parte dos clientes impede a abertura de formalização e o uso da CAF ([00:16:48](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.8c68yvsxo2vy)). A equipe discutiu a necessidade de adicionar uma mensagem de aviso na tela para orientar o usuário e a possibilidade de implementar uma melhoria futura onde a CAF identifique o problema automaticamente e solicite um novo documento, evitando que o lead seja perdido ([00:18:05](https://docs.google.com/document/d/18RCWqO9EINrNEO_pBTNOhnDPskqQHrIrB3jQFyznABI/edit?ouid=108913238464406425154#heading=h.wavzxjlgxfte)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XIW3z0AhgJ1rd6tmiU5XDxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 16, 2026

## **\[Trust\] Daily - Transcrição**

### **00:03:49**

  

**Luiz Morais:** Opa, bom dia. Desculpa aí a demora.

**Gustavo Akira Uekita:** Tranquilo, você foi o primeiro a chegar. Não há você é o primeiro.

**Luiz Morais:** Eu pensei que pensei que Henrique

**Gustavo Akira Uekita:** Se você foi o segundo a chegar, né, amigo?

**Luiz Morais:** ia é Pensei que Henrique ia entrar também.

**Gustavo Akira Uekita:** Eu também. Aparentemente nós estamos. Olha só.

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** Pois band

**Luiz Morais:** Olha aí,

**Henrique Luiz Sousa:** E aí,

**Gustavo Akira Uekita:** Henrique

**Luiz Morais:** Ren acabou de falar de seu nome aqui.

**Henrique Luiz Sousa:** gente?

**Gustavo Akira Uekita:** o Já falou assim: "Desculpa a demora". Eu tava assim, cara, se você foi o segundo a chegar,

**Luiz Morais:** entrar.

**Gustavo Akira Uekita:** eu acho que não tem muita demora assim.

**Henrique Luiz Sousa:** Ai, ai. Acho que o Guin não vem hoje. Então, somos somos nós.

**Gustavo Akira Uekita:** É o Thiago falou que não vem.

**Luiz Morais:** Então vamos lá ontem. subir os eh os novos paraa produção. Tinha até falado que subir antes de ontem, mas eh precisou fazer alguns cima de web, eh porque ele não tava reconhecendo subrota, aí o diria que tava rodando, mas quando batia na tela de sucesso no CJ web, eh, depois que liberou o Goldersp, tava dando tela branca, ajustei.

  
  

### **00:05:22**

  

**Luiz Morais:** Depois precisou, deixa eu usar um fio para ele. Ah, depois que começou a rodar em produção, ele ficou reclamando, deu uns erros lá quando a gente verificou era questão de Rochane da Único, também sobre FPR para ajustar. Eh, tá rodando OK, acompanhei. Então, não teria mais nenhum eh problema. Já criei os épicos, vocês já viram lá no no canal para descontinuar No. os antigos, os microfones antigos. É, coloquei um spike lá também. Acho que no pós dele vale a gente para discutir questão sobre priorizar. Cheguei a conversar com o Gui, o privado, tava esperando ele entrar aqui para pra gente discutir essa questão de Mas vamos pro pós por último, eh, por isso das botem blocked eh, para ver os painéis que ainda tava faltando dados. Ah, fazer ele até a próxima dele, mas também tirando um tempo para finalizar de dessa forma. A minha parte é só isso.

**Gustavo Akira Uekita:** Só tudo isso aqui. Opa, beleza pessoal. Eh, ontem a gente identificou junto com o Ronaldo um problema lá em 10, que eles não tinham os nossos novos enuns, que era a questão de a GRON policy, approve policy, rejected policy.

  
  

### **00:06:59**

  

**Gustavo Akira Uekita:** Eu adicionei lá como innerce, já que a gente já tinha feito o inner search lá dentro, eu já sabia como funcionava, isso já adianta pro lado de 10, né? Hã, e também puxei o spike de adicionar o segundo fornecedor de documentoscopia, que seria a CAP, tá? Eu mandei um desenho hoje de manhã lá de como seria para vocês darem uma analisada antes mesmo de eu escrever o Spike pra gente já ter uma noção de como vai ser, tá? assim, a gente tem uma maior assertividade também, sem ter que ler tanto paraa primeira análise. Acho que é bom a gente fazer assim pra gente ter uma análises mais rápidas e também faseados, né, sem ter tantas tanto desenvolvimento, sem ter uma análise do time como um todo,

**Luiz Morais:** Perfetto.

**Gustavo Akira Uekita:** tá bom? E da minha parte seria isso. Além disso, eu tô fazendo algumas análises, principalmente questão de política, monitores, ã, tanto que nesse spike eu vou adicionar uma uma tarefa de política de acompanhamento pra gente não pra gente não ter esse problema, né, que a gente teve ontem em relação à política não tá atualizada pros novos paraos novos cenários.

  
  

### **00:08:09**

  

**Gustavo Akira Uekita:** Oh.

**Luiz Morais:** Thaagão falou lá, né? Esse dashboard deve est terminando agoração. Ele colocou outra

**Henrique Luiz Sousa:** B

**Luiz Morais:** coisa.

**Gustavo Akira Uekita:** Ele também colocou que tem alguns PRs abertos em relação à à documentação, tá, pessoal? Eu já fiz algumas verificações nas nas documentações que ele colocou, coloquei alguns comentários, mas eh são alguns PRs abertos, tanto em widgets quanto em Trust.

**Luiz Morais:** Boa. tento aqui fazer essa reão aí e porque eu foquei muito na questão pra produção e acompanhar isso aqui, Não, não ficar segurando

**Gustavo Akira Uekita:** Eh, Luiz,

**Luiz Morais:** muito.

**Gustavo Akira Uekita:** eu acho é só para mim ou a voz do Luiz deu uma leve trava, leve ID?

**Luiz Morais:** Tá, travou.

**Henrique Luiz Sousa:** Deu é uma robotizada aí,

**Gustavo Akira Uekita:** Ela é, deu uma

**Henrique Luiz Sousa:** né?

**Gustavo Akira Uekita:** agora.

**Luiz Morais:** Boa. Eh, vou até revisar essas coisas aí também e vou logo finalizar aqui o rascunho do chequin e mandar de vez e aí depois eu dou uma olhada no teu, porque eu já dei até uma lida, mas eu vi que vale dar uma analisada no código também, algo mais com calma.

  
  

### **00:09:33**

  

**Luiz Morais:** Então, mais para tarde aí eu dou lá também.

**Gustavo Akira Uekita:** E não, a ideia é exatamente essa, você eh a gente ter essa discussão, olhar o código, ele ficar o melhor caminho. lá é um desenho como sugestão, mas a gente pode discutir a para encontrar o melhor método pra gente.

**Luiz Morais:** Boa. Então, vamos paraa pós dele. Eh, depois a gente alinha com o Gui. Eu já comecei a a discutir esse assunto com ele,

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** só não falei sobre a priorização. Basicamente só falta isso. Eh, vou voltar um pouco atrás, porque o Henrique não tava na plan. Nós na plane foi falado sobre priorizar a essa demanda que o Akira tá ah e priorizar também alguns

**Gustavo Akira Uekita:** Угу.

**Luiz Morais:** ajustes no backoffice.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** São coisas bem pequenas. vai dar duas ou três tesques. Não tínhamos falado desse spike que descontinuar a os legados, mas o que vocês acha da gente priorizar já puxar esse spike aqui de levantar,

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** investigar quem ainda tá usando, qual a melhor estratégia, se a gente já consegue eh de vez já fazer o o novo shell e já passar de uma vez para todo mundo que importa o nosso MFE já importar o novo e matar o pod completo de Trust App ou se a ainda teria que manter pelo menos trs do lá no pod, mas não precisar, mas ficar criando códigos novos nos MFS

  
  

### **00:11:08**

  

**Luiz Morais:** antigos.

**Henrique Luiz Sousa:** Ah, a a gente consegue. Bom, pera aí, vamos uma coisa de cada vez. O spike eu daria uma seguradinha por enquanto pra gente focar no que que a gente que o Gu trouxe de prioridade. Ã, mas não sei mais para para agosto assim, eu já começaria a olhar um pouco mais para ele. Porém, e eu comecei a pensar aqui, será que a gente consegue dire eh tentar direcionar do de trust já pro CJ Widget para ficar transparente

**Gustavo Akira Uekita:** Mm.

**Henrique Luiz Sousa:** para quem tá usando U kom. exponente.

**Luiz Morais:** Eu tava pensando até hoje à tarde fazer um um bate-papo rápido com o Cloud para ver se era

**Henrique Luiz Sousa:** É.

**Luiz Morais:** algo rápido. Fosse algo rápido, acho que a gente ia mandar SPR,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** a gente já matava pelo menos os MFEs de biometria, documentoscopia e aí ficaria usando no pod apenas o aquele trust apps

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** e Y. Isso já evitaria a necessidade de ficarmos criando eh coisas novas nos MFS.

**Henrique Luiz Sousa:** Mhm.

**Luiz Morais:** Legais.

**Gustavo Akira Uekita:** Eh, só tem um um ponto.

  
  

### **00:12:27**

  

**Gustavo Akira Uekita:** em relação a isso, tá pessoal, que a gente teria que conversar com os outros para fazer direcionamento da própria URL, tá? Porque a gente tem dois consumidores que utilizam os MFS diretamente,

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** que seriam tanto biometria, biometria lá em biometria e documentoscopia em benefícios e documentoscopia

**Luiz Morais:** É,

**Gustavo Akira Uekita:** em auto equity, se eu não me engano.

**Luiz Morais:** é, nesse caso não dá para ser transparente.

**Gustavo Akira Uekita:** É porque a gente teria que o que que acontece?

**Luiz Morais:** Так.

**Gustavo Akira Uekita:** Eles usam o RL diretamente pro microfrontchand. Eles têm lá o parcel e eles usam oll do microfrontend especificamente. A gente teria que mudar essa URL e verificar se não ia ter nenhum tipo de ah inconsistência ou alguma coisa nesse sentido. Eh, esse na verdade é o meu maior medo em relação à a à retirada dos novos dos microfrontends eh em relação ao pessoal que usa diretamente na própria experiência. sem se todo mundo já tivesse migrado para nova experiência, seria muito mais fácil. A gente poderia simplesmente desligar tudo e ia dar certo por causa que via link a gente só direcionava pro novo microfrontend, estaria tudo tranquilo.

  
  

### **00:13:39**

  

**Gustavo Akira Uekita:** Ã, em relação a aos fluxos que precisa mesmo migrar, a gente pensar em migrar como interce ou mesmo falar com as equipes responsáveis, seria mais benefícios e autoequity. Autofim é via link e em relação à recuperação de conta é no app, tanto recuperação de conta como top auto equity também aí no app, então não teria tanto impacto nesses casos. Agora benefício de autoequity via hub tem que ter uma maior maior cuidado, tanto que eh eles não tm a tela de sucesso, tá? Então eles já estão uma versão atrás do que os novos widgets.

**Luiz Morais:** Eh

**Gustavo Akira Uekita:** Então os novos widgets, por exemplo, quando você tem lá, você faz o fluxo, no final vai ter uma tela de sucesso nossa. Quando você vai pelos antigos MFs, você não

**Henrique Luiz Sousa:** P

**Gustavo Akira Uekita:** tem.

**Luiz Morais:** Então não é tão não é tão tranquilo fazer uma parte de fazer parcial transparente é inviável 100%.

**Gustavo Akira Uekita:** Eh, eh, sim. Esse é o problema, né? Transparente 100%. Só se a gente conseguisse de uma forma pegar aquela URL que eles forem bater,

**Henrique Luiz Sousa:** SK

**Gustavo Akira Uekita:** né, do microfront e a gente redirecionar pro novo.

  
  

### **00:15:01**

  

**Gustavo Akira Uekita:** Mas mesmo assim ainda a gente teria que ver se não ia dar algum problema dentro da experiência deles, né? por causa que a gente tem que

**Luiz Morais:** Aí só se a gente apontasse o domínio, a gente apontasse o domínio,

**Gustavo Akira Uekita:** pensar.

**Luiz Morais:** a gente redirecionasse o domínio. você ficar poderia ficar transparente para

**Gustavo Akira Uekita:** É,

**Luiz Morais:** eles,

**Gustavo Akira Uekita:** mas aí a gente teria o problema de ver se não teria nenhuma incompatibilidade de versão por causa que o Host

**Luiz Morais:** não isso tem, isso tem,

**Gustavo Akira Uekita:** manda.

**Luiz Morais:** porque a gente teria que tratar isso daí, fazer algum algum melhor, porque o contrato é diferente, tem a questão da autenticação.

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** É, talvez não compense seguir essa estratégia. Vale, vale mais a pena a gente fazer pensar talvez em fazer um innerce mais paraa frente para atualizar

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** ou negociar com os times essa priorização.

**Luiz Morais:** é muito que a gente gastaria um tempo

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** Eh, tá.

**Luiz Morais:** ali.

**Gustavo Akira Uekita:** a gente teria que fazer um work around muito grande. O tradeof não tradeof mais fácil é fazer o source.

  
  

### **00:16:02**

  

**Henrique Luiz Sousa:** Sim.

**Luiz Morais:** Pô, então no caso a

**Henrique Luiz Sousa:** E a biometria via link, tá?

**Luiz Morais:** gente

**Henrique Luiz Sousa:** A gente já conseguiu migrar pro componente ou

**Gustavo Akira Uekita:** Ah, não,

**Henrique Luiz Sousa:** não?

**Gustavo Akira Uekita:** isso é também uma das partes que o Luiz estava falando, né,

**Henrique Luiz Sousa:** Ah,

**Gustavo Akira Uekita:** que é

**Henrique Luiz Sousa:** tá.

**Luiz Morais:** tem relação aí com tudo isso.

**Henrique Luiz Sousa:** Da spike também, pô.

**Luiz Morais:** Eh,

**Henrique Luiz Sousa:** Eu eu só fiquei na dúvida desse ponto.

**Luiz Morais:** 70% do que falamos,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** 70% do que falamos envolve isso daí.

**Henrique Luiz Sousa:** Uhum. Uhum.

**Luiz Morais:** Então pode concluir o mesmo.

**Henrique Luiz Sousa:** Tá. Tá bom. É,

**Luiz Morais:** Então a gente então a gente prioriza aí a solução adicional de

**Henrique Luiz Sousa:** pode falar.

**Luiz Morais:** documentoscopia e o backoffice,

**Gustavo Akira Uekita:** É, a gente tem as três,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** a gente tem as três spikes, né? Tanto a spike de back end,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** que é a solução adicional de documentoscopia, a gente tem a do backoffice e a gente tem a das telas do front end pro para certo.

  
  

### **00:16:48**

  

**Gustavo Akira Uekita:** Então a gente tem três spikes.

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** Por que a gente faz o back end front end? Porque eles não são interdependentes. Então a gente consegue entregar o back endgando valor já para parte de documentoscopia manager sem necessariamente entregar o front end.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** Na parte do backops tem uma pendência de renda também, coisa pequena. Só para persistir a renda da pessoa.

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** Ah, pessoal, só o último pós del aqui,

**Henrique Luiz Sousa:** Ah.

**Gustavo Akira Uekita:** mas esse aqui é só para um aviso mesmo. Ã, alguns dias, a sexta-feira passada eu mandei um tópico lá no ProDtec, de ProTtec, é mais pra Érico também, então por isso que eu não tô tocando tanto no assunto. É que a gente tem um cenário bem específico em que um cliente mandou uma um documento com senha pra gente pra gente analisar.

**Henrique Luiz Sousa:** Ah.

**Gustavo Akira Uekita:** Ã, o que que acontece? Se o documento vem com senha, a gente não consegue, a gente não consegue abrir formalização, não consegue abrir a CAF também não.

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** consegue abrir, então não tem como fazer uma análise em cima, isso gera um refluxo no futuro, né?

  
  

### **00:18:05**

  

**Gustavo Akira Uekita:** Hoje eu acho que o o eu não sei o que acontece lá em formalização, mas e eles eles conseguem ver o que o documento tem 100, eles podem fazer algum algum fix em cima disso. A grande questão é que a gente não tem nenhuma informa nenhuma dica,

**Henrique Luiz Sousa:** Tá.

**Gustavo Akira Uekita:** nenhum aviso explicando que não é para enviar esse tipo de documento.

**Henrique Luiz Sousa:** Mhm.

**Gustavo Akira Uekita:** Isso meio que fica subjetivo ao usuário entender. Só que ficar subjetivo ao usuário e entender é um pouco ruim, porque isso pode gerar um retrabalho muito forte pra formalização no futuro.

**Henrique Luiz Sousa:** É.

**Gustavo Akira Uekita:** Se tiver mais casos desse, por exemplo, quando eu pego uma conta da Congas, ela vem com 100 PDF.

**Henrique Luiz Sousa:** Uhum. É, Itaú também.

**Gustavo Akira Uekita:** Tá.

**Henrique Luiz Sousa:** Boleto banco, o boleto da fatura do cartão, por exemplo. É,

**Luiz Morais:** Не.

**Henrique Luiz Sousa:** vai eh vai ter vai precisar adicionar uma mensagem na tela,

**Gustavo Akira Uekita:** Sim.

**Henrique Luiz Sousa:** mas se ele mandar assim é recusado, não tem o que fazer, né?

**Gustavo Akira Uekita:** Sim. É, é exatamente.

**Henrique Luiz Sousa:** Uhum.

  
  

### **00:19:02**

  

**Gustavo Akira Uekita:** E é por isso que eu falei que eu tava esperando mais a Érica voltar para discutir sobre essa nova mensagem.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Akira Uekita:** Mas é só para avisar que possivelmente a gente vai ter esses

**Henrique Luiz Sousa:** Bom.

**Gustavo Akira Uekita:** casos.

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** Recusa perde o lit ou ou manda

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** É.

**Luiz Morais:** pro

**Gustavo Akira Uekita:** vai mandar para formalização porque provavelmente vai dar um zone na

**Henrique Luiz Sousa:** É, eles vão ter que solicitar um novo,

**Luiz Morais:** vai dar um greyzone, né? Eu ver,

**Henrique Luiz Sousa:** né?

**Luiz Morais:** vai dar um greayone.

**Gustavo Akira Uekita:** política.

**Luiz Morais:** Beleza, não perde o lead. Joga com greayon, vão lá, provavelmente vão mandar de

**Henrique Luiz Sousa:** Aliás, esse é um cenário que dá para automatizar,

**Luiz Morais:** eh

**Henrique Luiz Sousa:** né? Se a gente souber a resposta, se a CAF identifica isso, que eu acho que sim,

**Luiz Morais:** perfeito.

**Henrique Luiz Sousa:** né? Baseado nessa resposta,

**Gustavo Akira Uekita:** Uhum.

**Henrique Luiz Sousa:** podia já solicitar automaticamente

**Luiz Morais:** Boa.

**Henrique Luiz Sousa:** outro.

**Gustavo Akira Uekita:** Sim. É, é uma melhoria possível.

**Luiz Morais:** Deixa eu dar um um post lá de release lá de melhoria.

**Gustavo Akira Uekita:** É, vai ficar no backlog como melhoria, gente. Muito bom.

**Henrique Luiz Sousa:** Boa,

**Gustavo Akira Uekita:** Boa.

**Henrique Luiz Sousa:** boa, gente. Valeu, então.

**Gustavo Akira Uekita:** Valeu, pessoal. Bom dia e bom trabalho.

**Henrique Luiz Sousa:** Bom dia,

**Luiz Morais:** Valeu, pessoal.

**Henrique Luiz Sousa:** né?

**Luiz Morais:** Bom dia,

**Henrique Luiz Sousa:** Ciao. Ciao.

  
  

### **A transcrição foi encerrada após 00:20:09**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
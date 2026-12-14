# **ð Observações**  

 jul. 3, 2026

## **\[Orchestration\] Daily**

convidado [Core Components - Arquitetura Auto/Home & Implantação - Devs](mailto:arquitetura-auto-he-devs@creditas.com) [Core Components - Orchestrator & LAP - Devs](mailto:orchestrator-lap-devs@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Raul Sobota](mailto:raul.sobota@creditas.com) [Ronaldo Dias](mailto:ronaldo.dias@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com) [Luiz Morais](mailto:luiz.morais@creditas.com) [Thiago Lobo Da Silva](mailto:thiago.lobo@creditas.com) [Gustavo Akira Uekita](mailto:gustavo.uekita@creditas.com) [Guilherme Malinski](mailto:guilherme.malinski@creditas.com) [~~Erika Miwa Takahama~~](mailto:erika.takahama@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Orchestration\] Daily](https://calendar.google.com/calendar/event?eid=M2RhNGZjZWc5Y2YxM3U0ZG9rb25kbmJkMHRfMjAyNjA3MDNUMTMwMDAwWiBjXzAxNGU2MGUwMTYzN2U3NWMyOGUxNTE2OWFjMzM2NDBjMThiYWYxMGQ4NjI5M2NlZDdjYjZmYzg3ZWZhMDczNDJAZw) [Notes - \[Orchestrator/Arq. AE/HE\] Daily](https://docs.google.com/document/d/1pNZ5MFymUb4Q0h18ktmri6q6y0RFmxsyGZVr8XCjYlc/edit)

Registros da reunião [Transcrição](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?usp=drive_web&tab=t.aqp628kyukn4) 

  
  

### **Resumo**

O alinhamento técnico cobriu otimizações de fluxo, integrações de contratos e decisões sobre a arquitetura de backoffice.  
  
**Refatoração e Integração Técnica**  
A equipe concluiu a refatoração do processamento de dados e validou a integração do fluxo de contrato na Hub. As tarefas de backlog obsoletas serão canceladas devido à automação do sistema.  
  
**Atualizações de Fluxo Operacional**  
A ativação de sinalizadores de workflow foi agendada para segunda-feira com riscos monitorados. Correções no Java garantiram maior determinismo na recuperação de metadados de leads.  
  
**Arquitetura e Migração Backoffice**  
Decidiu-se que a criação de tarefas de backoffice será independente da migração de fluxo. Será desenhado um modelo futuro para integrar essas tarefas ao orquestrador.

  
  

### **Próximas etapas**

  - \[Gustavo Bertolino\] Criar tarefas de correção: Mapear e criar tarefas para filtragem de documentos e notas.
  - \[Vinicius Rodrigues\] Ajustar flag de workflow: Alterar as flags dos IDs ativos no fluxo na segunda-feira de manhã.
  - \[Renan Santos\] Testar Renda Variável: Validar o fluxo de Renda Variável para o perfil empresário no ambiente de staging.
  - \[Ronaldo Dias\] Contatar Henrique: Solicitar que Henrique investigue problemas nos componentes relacionados ao processo de BSP contracts.
  - \[Luiz Morais\] Verificar migração: Discutir com Guilherme detalhes sobre a migração de biometria e documentoscopia para o Backoffice.
  - \[Renato Filippelli\] Compartilhar migração: Comunicar ajustes realizados na migração da API de Clix NV3 para as equipes afetadas.
  - \[Gustavo Bertolino\] Desenhar fluxo: Elaborar um esquema detalhado sobre a integração entre o orquestrador e o backoffice. Estressar o processo para antecipar possíveis necessidades de retrabalho na inteligência da aplicacao.

  
  

### **Detalhes**

  - **Análise de Código e Revisão**: Gustavo Bertolino discutiu a revisão de código para o CRUD do novo subcurso de motivos na Lap, abordando a filtragem de documentos e notas. Mariana Munari Sampaio mencionou estar ajustando a documentação e o desenvolvimento do processo de dados para evitar conflitos com um pedido de alteração (pull request) pendente ([00:00:03](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.aq27xfifa0qw)).
  - **Atualizações de Desenvolvimento e Design System**: Mariana Munari Sampaio está trabalhando no redirecionamento pós-PIX, enquanto a tarefa do design system permanece em espera. Renato Filippelli assumiu uma tarefa do quadro de atividades, e Gustavo Bertolino esclareceu que a história em questão contém subtarefas, as quais foram atribuídas a si para manter o progresso ([00:02:41](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.1wkas9rjac9w)).
  - **Componente de Inspeção**: Thiago Kido adicionou eventos de clique ao componente de inspeção com base na tabela de especificações da Érica, corrigindo a falta de eventos. Renan Santos sugeriu que, após a entrega prioritária, a equipe deve estender a implementação de eventos de clique para outros microfrontends ([00:04:13](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.ks6wrzhcofk6)).
  - **Spike de Risco e Modelagem de Workflow**: Vinicius Rodrigues reportou que a Spike de risco discutida com o time da Bruna não precisa de ação imediata, pois leads descartados já são direcionados para a esteira antiga. Quanto à modelagem do workflow, o pedido de alteração está aberto e os testes serão concluídos na manhã seguinte ([00:05:35](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.r43281bpzl38)).
  - **Consenso sobre Comportamento de Descarte**: Renan Santos e Vinicius Rodrigues concordaram em marcar a Spike de risco como concluída, dado que a reunião de alinhamento ocorreu. A equipe aguardará a proposta final para decidir se mantém o fluxo atual de descarte apenas ao final do processo ou se altera o fluxo ([00:06:52](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.7cwmhi63hcqt)).
  - **Notas, Eventos de Renda e Residência**: Luiz Morais confirmou que o campo de nota no fluxo de aprovação será opcional com label explícita. Gustavo Akira Uekita relatou a inclusão de eventos de page view e clique nos componentes de renda e residência, além de ajustar o comprovante de renda variável para aceitar seis arquivos ([00:07:51](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.gz9p7u42pfp0)).
  - **Validação de Fluxo de Renda Variável**: Gustavo Akira Uekita explicou que a renda variável aceita seis comprovantes sem a divisão de renda fixa e variável. Ronaldo Dias e Renan Santos discutiram a necessidade de validar esse fluxo para empresários, com Renan Santos planejando testes manuais via CPF e a necessidade de remover o filtro rígido de CLT na regra de negócio ([00:09:22](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.i38urvmzidjs)).
  - **Refatoração do Processamento de Dados**: Mateus Alcova informou que removeu a dependência de etapas (steps) na tela de processamento de dados e subiu as alterações para o ambiente de staging. O carregamento de documentos já está em produção, embora a equipe deva monitorar as permissões de edição de documentos ([00:12:25](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.if31pit9nmv7)).
  - **Ajustes Operacionais (CCB e BSP Contracts)**: Renato Filippelli anunciou que o CCB-mãe foi desativado em produção para atender à necessidade da equipe de formalização. Além disso, a equipe iniciou a migração dos contratos de BSP para a API Clix NV3, monitorando possíveis impactos em staging ([00:15:00](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.9ji2h4532c9k)).
  - **Reporte de Erro em BSP Contracts**: Ronaldo Dias identificou um erro de alto impacto (bug) no fluxo de contratos BSP e planeja verificar com Henrique se o problema está relacionado à desativação do CCB-mãe ou à configuração da unidade de negócio ([00:16:22](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.psh1oblory0l)).
  - **Cancelamento de Tarefas no Backlog**: Renan Santos e Mateus Alcova revisaram o backlog e confirmaram que a refatoração realizada no processamento de dados torna desnecessárias as tarefas antigas que bloqueavam o fluxo. Elas serão canceladas, pois o sistema agora funciona automaticamente ([00:17:50](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.gpf0bkv9epn2)).
  - **Riscos de Habilitação de Workflow**: Vinicius Rodrigues alertou que, uma vez habilitados os sinalizadores (flags) de workflow, não será possível reverter o processo para leads que já transitaram. Aurelio Saraiva recomendou que a equipe planeje futuramente um estudo sobre processos de migração de leads entre fluxos para evitar interrupções ([00:20:44](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.eneqlfvj2rt4)).
  - **Correção de Determinismo**: Vinicius Rodrigues explicou que uma correção no JDK do Java permitiu que o sistema recupere metadados de leads e identifique corretamente o ID da equipe (team ID). Isso resolveu problemas de inconsistência em replays, tornando o processo mais determinístico ([00:23:31](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.th87xo5utih0)).
  - **Planejamento da Implantação de Segunda-Feira**: Renan Santos discutiu a ativação das flags na segunda-feira. Como o volume de leads é baixo, o risco é controlado, e a equipe alinhará o horário exato da implementação com os demais times ([00:25:48](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.lgp3ntjht4ed)).
  - **Gestão de Mudanças de Volume**: Renan Santos pontuou que a futura remoção da tag de "New Account" aumentará significativamente o volume de leads, mas essa mudança não será feita na segunda-feira para permitir um acompanhamento isolado das alterações atuais ([00:27:24](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.16wtt1uqhb97)).
  - **Validação de Melhorias de Layout**: Gustavo Bertolino propôs melhorias de filtragem (V2). Renan Santos reforçou a necessidade de validar qualquer mudança de layout ou funcionalidade com o design (Érica) antes da implementação para garantir que as expectativas de negócio sejam atendidas ([00:28:21](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.7ykt5596x9i)).
  - **Desenvolvimento da Hub**: Renan Santos e Mariana Munari Sampaio confirmaram que as tarefas de redirecionamento e polling na Hub estão em andamento ou concluídas. O funcionamento do botão de navegação para a próxima ação também foi validado ([00:29:24](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.oxa4sve1l9p0)).
  - **Integração do Step de Contrato**: Renan Santos validou que a integração do step de contrato está funcional, com Mateus Alcova e Mariana Munari Sampaio confirmando que a lógica necessária foi implementada e reflete corretamente na Hub ([00:31:15](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.l2ttp3ihtqnv)).
  - **Migração de Biometria e Documentoscopia**: Luiz Morais discutiu a migração dessas funcionalidades para o backoffice. Aurelio Saraiva e Gustavo Akira Uekita destacaram a importância de definir bem o que constituem tarefas de backoffice para evitar confusão com processos de fraude, mas concordaram que a criação dessas tarefas pode ser feita independentemente da migração de fluxo da política ([00:33:35](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.p3o1awc0o02n)).
  - **Consenso sobre Arquitetura de Backoffice**: Luiz Morais, Aurelio Saraiva e Gustavo Bertolino concluíram que, embora a criação de tarefas de backoffice seja independente agora, será necessário desenhar um fluxo futuro para quando essas tarefas forem integradas ao orquestrador e à aplicação, evitando retrabalho na migração para o documento digital ([00:37:33](https://docs.google.com/document/d/12-Tx8ReJcbVBhiniJQCK5xp7vKiN8lHEZwmKrZ8UVmM/edit?ouid=108913238464406425154#heading=h.rctwvcvmuk2m)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=OW7ubxzSvXWxvNv4XubCDxIWOBABMgUIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jul. 3, 2026

## **\[Orchestration\] Daily - Transcrição**

### **00:00:03**

  

**Luiz Morais:** Bom dia, pessoal.

**Gustavo Akira Uekita:** Bom dia,

**Renan Santos:** Bom dia,

**Gustavo Bertolino:** Bom dia,

**Ronaldo Dias:** pessoal.

**Gustavo Bertolino:** pessoal.

**Renan Santos:** Vamos começando aqui. Não, Gustavo.

**Gustavo Bertolino:** Bom, essas estão em COD review. Eh, o Crude ali do novo subcurso de motivos lá na na Lap já tá com as evidências lá no PR. Aí se puderem fazer o review pro para eu fazer o merit. Ah, eu tô vendo com Kido, como ele já tinha, eu mapei algumas, algum algumas correções aqui do tipo aquela filtragem, né, dos documentos e também a filtragem de notas, que eu tenho a suspeita que também não tá ocorrendo. Ã, o Kid, mas a gente vai se alinhar aqui para ver qual eh com quem vai ficar de fato essas correções ali pro não é blocante, mas é interessante a gente já ir corrigindo na minha parte.

**Renan Santos:** Mari

**Mariana Munari Sampaio:** Isso que tá em CO review é uma documentação do é um spec

**Renan Santos:** He.

**Mariana Munari Sampaio:** da dessa tarefa que tá em desenvolvimento do processando dados. Eu mandei pro Mateus ontem dar uma olhada, aí ele só falou que talvez precisasse ajustar uma coisinha que vai conflitar com o per que ele abriu, que é o que eu tô fazendo, que eu já tinha feito desenvolvimento nessa da processando dados.

  
  

### **00:02:41**

  

**Mariana Munari Sampaio:** Aí eu tô ajustando, tô analisando o que que tem na brand dele para eu fazer esse ajuste na minha e já passar essa do processando dados pra frente, que é aquele redirect no final pós pix. E essa que tá parada ainda segue parada que é do desenvolvimento do design system.

**Renan Santos:** Mateus por Renato tem uma r dev, mas acho que você não tá tocando nada aqui, né? Tá lá no tá com agora.

**Renato Filippelli:** Isso.

**Renan Santos:** Beleza.

**Renato Filippelli:** Deixa eu andar.

**Renan Santos:** Essa aqui será que tira do teu nome?

**Renato Filippelli:** Eu vou dar uma olhada nela. Não lembro o que que é.

**Renan Santos:** E daí tem uma ah spike eu lembro o que que era. Era uma uma uma análise adicional que a gente ia fazer lá dentro do mesmo é ali. Mas a história eu tô na dúvida

**Gustavo Bertolino:** A história tá comigo, na verdade.

**Renan Santos:** aqui.

**Gustavo Bertolino:** E o que eu o que tá dentro aí são subtarefas aí, tipo, por isso que tá dessa forma aí.

**Renan Santos:** Ah, tá. São aquelas subtesques que estão dentro dessa história.

**Gustavo Bertolino:** Угуm.

**Renan Santos:** Vou passar pro teu nome então, senão para a história andar comigo.

  
  

### **00:04:13**

  

**Renato Filippelli:** E aí ela tá em desenvolvimento,

**Vinicius Rodrigues:** Tur

**Renato Filippelli:** né?

**Renan Santos:** É, vou colocar nada. Beleza,

**Thiago Kido:** Bom, eh, eu tenho essa que tá em code review, eh, o lá o componente de inspection tava sem sem os eventos ali de pay.

**Renato Filippelli:** Ja.

**Thiago Kido:** E aí esse daí foi para adicionar esse caso.

**Renan Santos:** você tá colocando os eventos de clique já também,

**Thiago Kido:** É baseado no que a Érica tinha definido lá no É.

**Vinicius Rodrigues:** Так.

**Renan Santos:** que ela tá tabelinha lá.

**Thiago Kido:** M. Yeah.

**Renan Santos:** Tá boa. As os outros, a maioria, não sei se mudou de lá para cá, né? Quando eu vi, a maioria só tinha os page views, né? Eh, mas a gente tem esse esse ponto mesmo para encolhir os os cliqus, tá? Eh, acho que terminando aqui o que for prioridade pro paraa entrega, é uma coisa que a gente já poderia puxar pros outros microfrontes também, tá? De enviar os eventos de clique. Tem mapeado lá que depois a gente cria as histórias talvez. E é bom, é bom que já aproveitou aqui nesse que tava fazendo page view para colocar um clique também.

  
  

### **00:05:35**

  

**Vinicius Rodrigues:** Boa. Eh, a segunda spike ali que tá em não, na verdade, a primeira tesca em onhold é sobre, desculpa, é a segunda mesmo, tá? Que tá pequeno para mim. Essa segunda é referente aquele assunto que a gente ia tratar com o time de da Bruna ali ontem, né, sobre de risco. E a gente entendeu que ela não precisa ser feita agora, dado que a gente dado que nosso dado que quando o L é descartado, eh, ele cai no fall de pra esteira antiga, né? Então não fica visível ali, não fica tão claro que ele foi descartado. Então a gente entendeu que nesse primeiro momento a gente não precisa se preocupar com esse ponto agora, eh, e enquanto isso, a desenvolvimento ali é sobre aquele assunto que a gente tratou ontem ali na modelagem do workflow, tá? Que não descarta imediatamente quando o lead é é rejeitado no backoffice ou na análise automática para renda e residência. Daí já abriu o PR e aí eu vou concluir os testes pela manhã, tá? Naquela listinha que a gente tem ali no canal.

**Renan Santos:** Boas. Curiosamente, o comportamento atual tá do jeito que eles queriam, que é só concluir no final,

**Vinicius Rodrigues:** Já.

**Renan Santos:** quando acabar todos os states, né?

  
  

### **00:06:52**

  

**Renan Santos:** Eh, e a gente vai corrigir para voltar o o anterior, mas considerando que tem o fback tranquilo,

**Vinicius Rodrigues:** Exatamente.

**Renan Santos:** o que você explicou agora. Então, eles ainda vão fazer os desenhos, a gente vai alinhar lá como que vai ficar esse fluxo de fato, se a gente descarta cedo, eh, ou se a gente espera tudo acontecer para descartar só no final. Só tô um pouco na dúvida dessa spike ficar aqui, tá? como hold, porque essa análise é essa análise não é para outra semana ainda,

**Vinicius Rodrigues:** Pode ser que leve tempo, né?

**Ronaldo Dias:** É,

**Renan Santos:** vai demorar um pouquinho. Não sei se a gente não cancela ela ou ou a

**Vinicius Rodrigues:** Sim,

**Ronaldo Dias:** eu acho que eu daria um eu daria um dono porque de certa forma a gente fez a reunião,

**Renan Santos:** gente é para dizer

**Ronaldo Dias:** entendeu, né?

**Renan Santos:** também.

**Vinicius Rodrigues:** pode ser.

**Renan Santos:** Dá para dar um done com o que a gente discutiu na reunião ali só comout e

**Vinicius Rodrigues:** Não,

**Renan Santos:** depois a gente recria quando eles trouxerem a proposta final.

**Vinicius Rodrigues:** perfeito. Faça

**Renan Santos:** Aí fomos todos. Eh,

**Vinicius Rodrigues:** isso.

**Renan Santos:** acho que a gente não tava passando pelo board de trusth, né?

  
  

### **00:07:51**

  

**Renan Santos:** Mas se vocês quiserem comentar aí, quem tá aí é o Luiz e o Gustavo. M.

**Luiz Morais:** Isso. Eu confirmei com o Guilherme eh, que o campo nota eh vai ficar opcional no fluxo de aprovar também. Ele inclusive sugeriu para colocar o opcional na label para ficar

**Renan Santos:** Uma

**Luiz Morais:** explícito. Eh, já tô com esse PR aqui, já tô revisando o essa essa modal é compartilhada com com os outros contextos, então já vai aparecer em vistoria quando colocar isso opcional.

**Renan Santos:** dúvida ali, ele tem diferença quando é aprovado e quando é penciado no corpo? Ou se você colocar opcional no aprovado, ele vai ficar opcional no peniciado

**Luiz Morais:** Não,

**Renan Santos:** também.

**Luiz Morais:** pelo protótipo não tinha escrito opcional na nesse campo e tinha no outro. Então foi inferido que esse daí era obrigatório e aí foi colocado assim: a gente só vai tirar essa obrigatoriedade e deixar explícito na lei, mas todos os fluxos vão ficar igual com a mesma regra, todos os campos opcionais.

**Gustavo Akira Uekita:** Eh, da minha parte ontem eu fiz,

**Renan Santos:** ب

**Gustavo Akira Uekita:** eu também coloquei o page view e os eventos de clique nos componentes renda e residência. E também eu ajustei um ponto do comprovante renda variável que ele só tava aceitando três em vez de seis nesse caso, né?

  
  

### **00:09:22**

  

**Gustavo Akira Uekita:** por causa que no total o a gente aceita seis arquivos. Nos casos de CLT, que é assalariado, funcionário público e aposentado, são três de renda fixa e três de renda variável, que seriam a a renda fixa dele e renda variável. Na caso de renda variável, a gente aceita seis comprovantes diretos, né, sem ter essa divisão entre renda fixa e renda variável, porque é só renda variável na teoria.

**Renan Santos:** que eu entendi o que você quis dizer. Quando for quando for uma renda variável, a gente não mostra dois campos. mostra um campo só e esse campo aceita seis.

**Gustavo Akira Uekita:** Isso, isso é por causa que são experiências diferentes, né? A gente muda os textos, muda o modal e também só aparece um.

**Renan Santos:** Isso.

**Gustavo Akira Uekita:** Não tem aquele lá, aquele campo de quer comprovar uma renda extra. É só o só o upload lá,

**Ronaldo Dias:** Eh, esse foi até um ponto,

**Gustavo Akira Uekita:** só um upload.

**Ronaldo Dias:** a gente testou pelo menos o teste integrado ali, o CLT. Eh, seria bom a gente talvez validar o fluxo do renda variável do

**Renan Santos:** M.

**Ronaldo Dias:** empresário.

**Renan Santos:** Eu

  
  

### **00:10:28**

  

**Ronaldo Dias:** Eu não sei se a gente vai ter problema com os MOX aí, mas esse foi um que a gente não estressou na prática, né?

**Renan Santos:** tenho um CPF aqui, eu posso criar um link novo. Eu vou no automático pro CP, pro CLT lá, porque é o primeiro campo. Nunca, eu nunca troco,

**Gustavo Akira Uekita:** M.

**Ronaldo Dias:** Aham.

**Renan Santos:** mas eu vou trocar dessa vez para para ver o que que fala ali.

**Ronaldo Dias:** E com motores a gente tem que pedir para tirar a regra dura lá da PQ. Agora que eu tô lembrando desse ponto. Eu não sei se a gente já revu isso com eles, porque ela tá filtrando por por CLT,

**Renan Santos:** Ainda é,

**Ronaldo Dias:** né? Renda estável, né?

**Renan Santos:** ainda ainda não pedimos. Eh, tô pensando se é se é não é obrigatório, né, pra gente ir paraa segunda-feira ali. A gente pode já solicitar para eles, mas a gente consegue começar sem sem passar,

**Ronaldo Dias:** Sim,

**Renan Santos:** né, esses aí.

**Ronaldo Dias:** dá para fazer até pra gente ter um cheque se não tem mais nenhuma outra coisa que pode impactar também o o renda variável, né? Não sei se pode ter alguma coisa na política de contratos, alguma coisa assim que pode ter algum impacto aí.

  
  

### **00:11:24**

  

**Renan Santos:** É, aqui na a gente a gente vai acabar levando só renda fixa primeiro. Eh, já dá para testar parcialmente o componente pross de renda renda é fixa, né? Renda fixa, renda renda fixa ou renda de investimento no é renda estável,

**Ronaldo Dias:** Eh,

**Renan Santos:** né?

**Gustavo Akira Uekita:** Так. Yeah.

**Ronaldo Dias:** Ah.

**Renan Santos:** os de os de renda estável ali eles a gente consegue testar o componente já pros leades que precisarem comprovante. Eh, mas não vai passar nenhuma renda variável, a gente não consegue testar a variação do layout a princípio, mas dá para testar em staging por enquanto. E enquanto isso a gente solicita para eles mudarem lá. Eles já estão com uma pendência para mudar uma das regras pra gente, eh, que eles falaram que é simples. Então, imagino que mudar essa regra também é simples, porque na prática é remover, né? Tem uma regra lá que olha só para três itens, a gente vai remover e não vai olhar para isso mais.

**Ronaldo Dias:** olhar para passar tudo, né? Boa. Acho que antes do Renato,

**Gustavo Bertolino:** Ô

**Ronaldo Dias:** o Mat chegou. Não sei se a gente quer aproveitar passar pelos itens dele.

**Renan Santos:** Pode ser tranquilo.

**Mateus Alcova:** Foi mal, galera.

  
  

### **00:12:25**

  

**Mateus Alcova:** Eh, do meu item, basicamente, ué, não puxou em nada, mas eu eu tô com a tarefa lá de de não ter passado, né, para pra parte de contrato, né, e aí finalmente deu certo remover aquela questão de ficar adicionando steps para cair na tela de processando dados. Eu removi essa lógica e tudo que a gente já que o Renato vem comentando aí deu certo. Aí já subi em stage, tá? Então já é possível estressar ali os o atualizei o end to end e

**Renan Santos:** Вот.

**Mateus Alcova:** aí fiquei testando e deu certo. Eh, e eu vou mandar para PR agora, tá? Basicamente é isso. Ah, e o pilot de documentos também tá tá em produção já. Eh, já dá para testar também. Beleza.

**Renan Santos:** aquele de Ah, sei a correção lá, né?

**Mateus Alcova:** É do backoffice.

**Ronaldo Dias:** tinha dado o erro do tipo lá, né, na hora de subir.

**Mateus Alcova:** Isso.

**Renan Santos:** Beleza.

**Mateus Alcova:** No backoffice. Exatamente. E aí, eh, eu mantive a mesma o o botão, pessoal, ele tem permissão de document edit, tá?

  
  

### **00:13:44**

  

**Mateus Alcova:** Isso em prod, tá? Eh, igual o end point tem que o Kid colocou. Eh, então é bom, é bom a gente olhar as permissões também, tá? para para isso. Não sei como o CJ Tos eh fez essa questão. Partindo tem uma surpresa na segunda, beleza?

**Renan Santos:** Boa, Renato,

**Renato Filippelli:** Cara, o meu é pós dele, na real. É, se a gente acabou

**Renan Santos:** cara. A gente acabou. Eu queria só entender aqui o que que ficou. Considerando que a gente terminou tudo que tinha para terminar paraa entrega, então não tem tesque pendente ainda, talvez uma correção ou outra ali, tá? Mas do que ficou nos épicos aqui para trás, tá? do de desses que a gente tava tocando, que é o eh inclui os três componentes novos, a jornada de vistoria em si e a hub que tá aqui, mas já tá em progresso, na verdade, que é a são as telas da Hubing. Tem algumas tes aqui que são necessárias para segunda, algumas não. Eh, só que a gente tem pouco tempo aqui, não sei o que que é ter o p dele, Renato. Se for algo mais rápido, você pode puxar antes.

  
  

### **00:15:00**

  

**Renato Filippelli:** Boa. Eh, só trazendo acontecimentos de ontem, eh, não impacta diretamente, mas é bom todo mundo ficar ciente. A gente precisou desligar o CCB mãe em produção, ã, por conta de uma característica que o pessoal da de formalização precisa ter acesso ao docum ao contrato que o cliente assinou com a garantia, né? Eh, em resumo, a gente, o fluxo sempre foi enviar um um contrato só para formalização, mas nesse processo específico, como tem o contrato principal e o guarda-chuva, eles precisam ter acesso aos dois. Então, por hora, o pessoal de produtos, o Gui e a eh, eu não lembro quem esque, a Gabi, desculpa, eu tinha esquecido o nome, achou melhor desligar e só tá habilitado para quando tem cartão de crédito de fato, tá? não afeta o nosso fluxo, mas só compartilhando isso.

**Renan Santos:** Вот.

**Renato Filippelli:** E mais uma outra coisa, eh, a gente vai fazer um ajuste em BSP contracts, que a princípio também não é para afetar nenhuma BU. Então, nossos testes em staging, a gente vai fazer esse ajuste, que é migrar a para AP PI do Clix NV3. Eh, é um parâmetro por produto.

  
  

### **00:16:22**

  

**Renato Filippelli:** Em seja, a gente vai habilitar todos e vamos acompanhando ali. Se vocês identificarem alguma coisa, eu vou compartilhar assim que também essa mensagem, mas se identificarem alguma coisa, pode pingar na tradu ali, tá? É isso.

**Ronaldo Dias:** Boa. E Renato, aproveitando, eu vou dar um toque no Henrique ali para ver se componentes pode dar uma olhadinha. Não sei se pode ter a ver com esse processo de ter desligado ali a CCB mãe, mas subiu um bope e de alto eh com alguns problemas ali quando vai pelo fluxo de BSP contracts, tá?

**Renato Filippelli:** É, talvez o Neric tá fazendo isso,

**Ronaldo Dias:** Eh, eu acho que pode ter a ver com a BU.

**Renato Filippelli:** né?

**Ronaldo Dias:** Marcaram a primeira BU ali, né? Malvar e o e o Danilo. Eh, descobri até que o Marcelinho está no Alias. Precisa tirar entre esse alhas aí, mas pode ser que resping alguma coisa para cá,

**Gustavo Bertolino:** M.

**Ronaldo Dias:** tá? Só para já tá no radar aí também para pode ser alguma coisa nossa aqui também, tá?

**Renato Filippelli:** Bo

**Ronaldo Dias:** No.

**Renan Santos:** Boa. Só um segundo que eu tô fazendo uma bometriz. Eh, olhando aqui, então, vou pela ordem aqui.

  
  

### **00:17:50**

  

**Renan Santos:** Tá na tela certa? Não, eu tô sim. Ah, não tô. Tava com duas horas aqui. Pera aí. Agora gente que o Vine tem mais contexto, essas que estão backlog aqui, então nenhuma delas é para essa entrega de agora, né? Obrigatório.

**Vinicius Rodrigues:** Boa. Eh, deixa eu ver então.

**Renan Santos:** Aliás, esse aqui deveria ser, né? Remover.

**Vinicius Rodrigues:** Bom, bom ponto que é remover ali do processing data as tesques e skip,

**Gustavo Bertolino:** Ja.

**Vinicius Rodrigues:** né? Cara, eu tava refletindo se realmente a gente tem que remover, tá? Eh,

**Gustavo Bertolino:** He.

**Vinicius Rodrigues:** porque ela é é um step do início do fluxo,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** né? Então, eh, quando ela for rejeitada, ela já não vai fazer mais parte do processing data, né? Que é aquilo que a gente conversou justamente ontem, né? Quando deu um gray zone, o processing data considerou que a tes ainda tava aberta.

**Mateus Alcova:** E boa, Vini. Então, eu apliquei um ref total nisso aí, cara. Não precisa mais depender de steps,

  
  

### **00:19:02**

  

**Vinicius Rodrigues:** Legal.

**Mateus Alcova:** V. Aí é isso que eu tô mandando para Cara, eu não tinha visto essa tarefa. Desculpa. Eu criei uma nova lá embaixo,

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Pera aí.

**Mateus Alcova:** mas eh tem relação com isso,

**Renan Santos:** Mas era igual a essa.

**Mateus Alcova:** né,

**Renan Santos:** É que essa essa é antiga, né, cara? Essa aqui a gente tava considerando,

**Mateus Alcova:** da

**Renan Santos:** a gente ainda quando a gente discutiu, a gente ainda não tinha tomado a decisão de tirar a lista, que é o que você fez agora. Então,

**Mateus Alcova:** Entendi.

**Renan Santos:** se tirar resolve também, tá?

**Mateus Alcova:** Aham.

**Renan Santos:** Daí eu só cancelo ela aqui se a gente já resolveu.

**Mateus Alcova:** Aí já resolveu.

**Renan Santos:** Mas ela Ah,

**Mateus Alcova:** Pode cancelar.

**Renan Santos:** boa. Mas aí, Vini, sobre a tua reflexão, ela deveria não, considerando no estados anterior, né? Ela deveria, ela não deveria segurar o lead no processo emira, porque se ela tiver rodando, mas já tiver oferta disponível, eu já deveria mostrar a oferta pro cliente. Eu não preciso deixar ele travado por causa dela.

  
  

### **00:19:47**

  

**Renan Santos:** Esse aqui era o ponto dela não fazer parte do processo.

**Vinicius Rodrigues:** Ah, verdade.

**Renan Santos:** Mas o que o que o Mateus fez já resolveu.

**Vinicius Rodrigues:** Perfeito.

**Renan Santos:** Vou marcar cancelado aqui tudo.

**Vinicius Rodrigues:** Essa essa era a grande questão ali, né?

**Renan Santos:** Isso aí a gente teria que fazer o mesmo pros outros,

**Vinicius Rodrigues:** Ótimo.

**Renan Santos:** né? Que a gente estava falando de inspect, mas os três, as três isenções lá a gente teria que deixar rodando em paralelo com oferta.

**Vinicius Rodrigues:** Não, mas mas é que tem um agora já era, né? Mas tem é que tem um detalhe, né? Eh, se a se se a a a step de oferta já estivesse disponível, ela não ela ia mostrar a tela de oferta, né? Só mostra o próximo s data quando não tem nenhuma tesque de cliente para ser efetuada. Então,

**Renan Santos:** Isso.

**Vinicius Rodrigues:** imagine que o cliente execute a oferta e essas testes de inensão ainda estejam pendentes e não tem mais nada para fazer.

**Renan Santos:** Ah,

**Vinicius Rodrigues:** Aí ele teria que aguardar,

**Renan Santos:** entendi.

**Vinicius Rodrigues:** né? Mas agora que o M já refatorou, tá ótimo. Daí, ô Renan, as outras testes que tem ali, cara, são três, uma para cada change ID que a gente tem que habilitar no workflow, tá?

  
  

### **00:20:44**

  

**Vinicius Rodrigues:** Ainda residência e inspection. Daí, eh, não sei se a gente vai já vai habilitar isso na segunda do dia 6. Um ponto muito importante é que quando a gente habilitar não dá para voltar atrás, tá? Assim, vamos lá. Se passarem leads, eh, quando a gente habilitar e passarem leads no workflow, não tem como nos habilitar, porque se a gente fizer isso, a gente corre o risco de gerar um um processo não determinístico. Então, para aquele leader, ele vai dar um um ele vai quebrar e não tem mais o que fazer, tá? A gente testou esse cenário ali com o temporo e ele é irrecuperável.

**Renan Santos:** Não, sem problema pro Isso pro lead,

**Vinicius Rodrigues:** Daí

**Renan Santos:** né? Pro lead que passou. Se a gente se a gente fizer um RBAC, próximos leads normal, né?

**Vinicius Rodrigues:** isso aí os replays que eh isso acontece com replay, né? Quando esse lead voltar ali vai quebrar, mas se a gente desligar os novos não serão afetados. Pode falar, Aurel.

**Aurelio Saraiva:** Eh, não precisa fazer agora, tá? Mas só para ficar no radar, tá? Eu acho que a gente tem que resolver esse ponto aí, tá?

  
  

### **00:21:50**

  

**Aurelio Saraiva:** Que é processo de imigração. Ou seja, se eu removi uma etapa, desativei uma etapa do fluxo, né, eu deveria pegar todo mundo que tá lá habilitado com aquela etapa, né, disponível e conseguir migrar ele para uma outra um outro workflow ou uma outra distância ali, tá? Eh, para evitar esse esse quebra, tá? Porque assim, funciona bem agora que a gente não tem a esteira inteira rodando, né? Mas depois que a gente tiver 100% dos lead rodando, né? A gente pode ter um problema aí eh com isso, né? Mas é só para mas só para ficar no radar,

**Renan Santos:** Mas pro por pro por pro pro lei de andamento,

**Aurelio Saraiva:** tá? Pra gente olhar para depois

**Vinicius Rodrigues:** Legal.

**Aurelio Saraiva:** isso.

**Renan Santos:** você acha que teria que mudar também? Político já passou, porque se eu pensar, ele passou, por exemplo, ah, ele passou pela vistoria,

**Aurelio Saraiva:** Ah, não, não,

**Renan Santos:** vistoria tá

**Aurelio Saraiva:** não. Se ele já passou tudo bem assim, mas eh eu penso que eh tipo se eu removo uma etap inclusive do

  
  

### **00:22:30**

  

**Renan Santos:** pendi

**Vinicius Rodrigues:** Угу.

**Aurelio Saraiva:** fluxo, tá? Eh, numa estância que já tá rodando, a gente tem esses problemas também, sabe? Por exemplo, se eu tá se eu tô prevendo que tem uma etapa logo à frente X, né? Eh, o Flow, ele tá cravado já dentro da estrutura, tá? Tipo,

**Renan Santos:** o restante O restante do fluxo,

**Aurelio Saraiva:** ele ele já tem é uma é imutável, tá?

**Renan Santos:** restante do fluxo não vai ficar amarrado aquele workf se eu mexer nele,

**Aurelio Saraiva:** Então isso, isso. Então só para ficar no radar aqui,

**Renan Santos:** né?

**Aurelio Saraiva:** tá? Pra gente resolver, tá? Isso é um problema do do Temple e o pessoal do próprio Temple sabe resolver esse processo aí, tá? Então vale a gente depois puxar umas conversas com eles, né? Existe um processo de magist similar o do Camundo, tá?

**Vinicius Rodrigues:** Ah, legal. E só para reagir a isso, eh eh a gente já resolveu um outro gap que era identificar quem quem está e quem não está no rollout, que era uma coisa que não tava acontecendo aí no eh devido ao JDK do Java.

  
  

### **00:23:31**

  

**Vinicius Rodrigues:** Eh, então a gente resolveu isso e agora dá para est dá para avançar para essa para esse ponto aí que tu comentou aí agora que a gente já tem o link de cada pessoa, de cada de cada lead a cada team ID.

**Gustavo Bertolino:** Mas para cada lead não tinha a questão do versionamento dele pegar a versão de qual workflow ele tem ele tá rodando para aquela proposta, independente ela tá ser ter sido gerada antes ou depois do do deploy.

**Vinicius Rodrigues:** Não, boa go. A gente não é porque na na tempora, se você abrir a página inicial, tem uma barra de pesquisa lá que você consegue recuperar o leads que estão com o respectivo

**Renan Santos:** M.

**Vinicius Rodrigues:** tinid. A gente não a gente eh essa consulta ela não tava funcionando por conta do JDK do Java. Agora a gente corrigiu isso. A gente fez todo um warp ali para garantir de que quando o lead eh eh pinga no team ID para verificar se ele se ele entra ou não no rollout, quando ele entra, esse esse team ID fica amarrado ali nos metadados dele. Então agora a gente consegue recuperar. Isso não tava acontecendo antes.

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** Então antes meio que eh tava no freestyle mesmo, tá? Eh quando o lead chegava, ele olhava ali em tempo de execução se se aquele tinva ativo.

  
  

### **00:24:37**

  

**Vinicius Rodrigues:** Se sim, ele passava. Mas se você se você desse um replay, é como se ele nunca tiver é como se ele nunca tivesse passado naquele fluxo, porque não tava guardado no metadado dele. Então agora a gente fez essa correção para ficar mais determinístico,

**Gustavo Bertolino:** M.

**Vinicius Rodrigues:** tá?

**Renan Santos:** Boa, Ronaldo.

**Ronaldo Dias:** Eu só ia comentar que essas questões de mudança de fluxo a gente talvez teve menos ainda, mas trazendo experiência de Rome ali com Cam era relativamente comum a gente precisar fazer migrações, que sei lá, fez uma mudança maior, um refector maior ali no fluxo, não era nada de outro mundo, assim, era meio frequente a gente precisa fazer. Então acho que é importante a gente ter esse tipo de capacidade mesmo, tá? pode virar problema no futuro.

**Renan Santos:** Boa. Vale deixar uma spike prevista aí pra gente fazer esse estudo,

**Gustavo Bertolino:** A migração é pegar o o workflow novo e aplicá-los também,

**Renan Santos:** tá?

**Gustavo Bertolino:** aplicá-lo também para os leads do workflow anterior, né? Tipo os leades que estão ainda em voo ali, certo? que p que que eram baseados no workflow anterior.

**Renan Santos:** Bom, vamos seguir aqui só para fechar, já deu o nosso tempo, estamos aqui paraa outra lá.

  
  

### **00:25:48**

  

**Renan Santos:** Só uma dúvida aqui dessa, Vini. O essas três aqui é flag flag mesmo? É lá no temporar ou é

**Vinicius Rodrigues:** É, é um PR.

**Renan Santos:** código?

**Vinicius Rodrigues:** Tu manda um PR adicionando no o change ID lá no ar de change ids ativos, tá?

**Renan Santos:** Ah, beleza.

**Renato Filippelli:** Vale deixar pronto já.

**Renan Santos:** Aí é para

**Vinicius Rodrigues:** É a a tesquec aí.

**Renan Santos:** segunda-feira

**Vinicius Rodrigues:** Se você mandar já já tá com todas as instruções. Se você mandar pro Cláudio, ele já sabe o que fazer,

**Renan Santos:** boa. Eh, a gente não tem um horário para subir na segunda ainda, tá? Vamos,

**Vinicius Rodrigues:** tá?

**Renan Santos:** vamos discutir com o pessoal ali, dependendo do horário, a gente já pode deixar pronto hoje. Se eles quiserem já a segunda de manhã, eh, se a gente tiver um tempinho durante manhã para subir à tarde ali no na segunda, aí a gente pode fazer isso na segunda de manhã, tá? Fazer o ajuste ali na segunda de manhã e preparar o restante das coisas, mas ainda não sei,

**Vinicius Rodrigues:** Sì.

**Renan Santos:** não sei dizer, tá, que horário que a gente vai subir.

**Vinicius Rodrigues:** Aí,

**Renan Santos:** Mas beleza,

  
  

### **00:26:34**

  

**Vinicius Rodrigues:** Renan, só um ponto,

**Renan Santos:** era só essa dúvida.

**Vinicius Rodrigues:** é, é, como são poucos lees, a gente não tem que se preocupar em ter um rollout espacial, né? Eh, que é o que a gente chegou até comentar aqui essa no início dessa semana,

**Renan Santos:** Não.

**Vinicius Rodrigues:** mas aqui são poucos leads. Se der ruim, é aquele lead, infelizmente, vai acabar eh não sa não se se comportando da maneira adequada, mas tudo bem, né?

**Renan Santos:** Isso não tem problema ainda, cara.

**Vinicius Rodrigues:** பண்ண겠습니다.

**Renan Santos:** O que o que o que vai mudar agora com o deploy, sem a gente mexer na flag e sem mexer lá no filtro do da APQ, é que sei lá, de 500 leads que passam hoje, a gente descarta 300, passam, ficam só 200 na esteira mesmo, aprovada em crédito em todas as isenções, por exemplo. Eh, a esses 300 ali que a gente tá descartando, a gente vai deixar de descartar. A gente vai ter o dobro do fluxo mesmo daqui pra frente, mas é o dobro, sei lá, dobro de 100, dobro de 150, não é tipo mais 1000, mais um monte de usórios, tá?

  
  

### **00:27:24**

  

**Renan Santos:** É um volume baixo assim de ainda de pessoas. Então não vamos ter problema com o flag, talvez para depois, cara. O que o que vai dar um aumento maior é a gente mexer no new account, que é uma ideia lá, tá? A gente tirar o o a tag de new account lá, a a marcação e passar a leads que são que já tem conta na Creditas proira nova. Esse tem um volume maior hoje, vai dar vai dar um aumento grande assim, tá? Mas esse não tá não vai ser não é para segunda. Princípio,

**Ronaldo Dias:** É,

**Renan Santos:** motores ainda tá analisando lá.

**Ronaldo Dias:** acho que até melhor não ser segunda, mas deve ser em breve, tá? Acho que é só pra gente isolar também mudanças,

**Renan Santos:** É.

**Ronaldo Dias:** né? a gente conseguir acompanhar de forma mais isolada cada coisa.

**Renan Santos:** Eh, só só falar rápido. Beleza. O de vistoria aqui queid você já tá pegando coisas que é dois, né? Não tem nada mais pendente, né? Dessas testes aqui são todas melhorias, certo?

**Gustavo Bertolino:** Eh, essas testes eu que criei e eu entendo que são testes tarefas de V2. Ô, ô,

  
  

### **00:28:21**

  

**Renan Santos:** Ah,

**Gustavo Bertolino:** Renan.

**Renan Santos:** eu deduzi pelo V2 que tá escrito aqui, mas queria só

**Gustavo Bertolino:** É, aí tem as do filtro lá que o Renato mencionou ontem,

**Renan Santos:** confirmar.

**Gustavo Bertolino:** que eu entendo que que também não são blocantes, mas é interessante a gente já deixar mapeadas aí de filtrar os documentos. E também eu tô com a suspeita de que as notas lá em cada tarefa não estão sendo filtradas. Então eu vou criar a tarefa, adicionar nesse nesse nesse nesse spike para já ficar pra gente não perder do radar.

**Renan Santos:** Boa. Eh, eu vou sugerir a gente ter um cuidado com mudança de layout, tá? que que surge da nossa percepção ali. É bom sempre validar com design primeiro, se tem que ser assim ou não. Tipo, boa sugestão do Renato, faz todo sentido, mas ainda assim passa pela Érica ali. Érica vai verificar por formalização se para eles faz sentido ou não faz.

**Gustavo Bertolino:** Tá.

**Renan Santos:** Mas esquema das notas, tá? Notas é muito provável que eles queiram que tenha o histórico mesmo. Então, eh, não não criaria história ainda, tá? Vamos primeiro pedir ali para design validar e que faz sentido ou não dessas sugestões e daí a gente puxa pra parte técnica, né,

  
  

### **00:29:24**

  

**Gustavo Bertolino:** Boa.

**Renan Santos:** pra gente não ficar no vai vem, senão a gente vai lá, ó, implementa da eles falam:

**Gustavo Bertolino:** Beleza.

**Renan Santos:** "p\*\*\*\*, não gostei, quero que fique assim". Então é melhor que eles desenham primeiro exatamente como eles querem para daí a gente implementar. Boa. Então,

**Gustavo Bertolino:** Сто.

**Renan Santos:** vistoria fechou e hubo que é um ponto que eu até tinha falado com a ali, Maria, acho que, mas acho que a gente já avançou, né, nas tesques ali que são mais pro pr pra entrega lá.

**Mariana Munari Sampaio:** Yeah.

**Renan Santos:** A hub é uma preocupação maior porque nos testes é o que ainda não tá completo, né, funcionando como a gente espera, mas a gente sabia que tá vend andamento. Aí queria ver tua percepção aqui, Mari. Agora eu esqueci. Eu te passei as testes lá que a gente meio que considerou que seriam V1, né? Que é essa aqui, tesque 7. Ah, vou eu vou recuperar ali, mas se quiser comentar, hein?

**Mariana Munari Sampaio:** É, eu acho que era sete e a do puling na hub, né, que faltou.

**Renan Santos:** Vamos ver aqui. Tesque 5, tesque 7,

  
  

### **00:30:19**

  

**Mariana Munari Sampaio:** Ja.

**Renan Santos:** tesque 8. Isso. Ping rub aqui. Então, C cinco não tá aqui. Ele deve tá D. já foi concluído. Aí ficaria tesque 7,

**Mariana Munari Sampaio:** Угу.

**Renan Santos:** que é o processo neira direciona, que é o que tá em andamento. E acho que a outra a questão do punem da hub da hub não é crítico, tá? Eu acho legal fazer na sequência também, mas concluindo essa aqui que é do time out, acho que a gente fecha lá a hub. Então eu tô entendendo que assim que foi concluída, a gente já tem os três componentes, certo?

**Mariana Munari Sampaio:** Sim.

**Renan Santos:** Boa. Perfeito. Eh, e aí a minha dúvida é se ele tá aquela aquela experiência que eu ainda não vi, tá? Aquela experiência de ter o botão no topo para ir paraa próxima ação, isso tá funcionando

**Mariana Munari Sampaio:** Tá, eu fiz,

**Renan Santos:** também.

**Mariana Munari Sampaio:** eu tinha feito numa tarefa separada que era a questão do do banner lá com os textos, né? Aí como tinha ficado numa tarefa separada,

**Renan Santos:** Lá,

**Mariana Munari Sampaio:** não tava atualizando junto, mas eu finalizei ela também ontem.

  
  

### **00:31:15**

  

**Renan Santos:** boa, fechou. Então eu vou aproveitar para testar isso aí. Hub. A tesca tescite que eu tô ali, eu tô na vistoria agora. É, dá para testar já com vistoria. Aí uma uma outra dúvida, aquela questão do contrato lá, você resolveu o problema do processo deira, né, Mateus? Mas aquela step do contrato, a gente tem teste para isso já? Eu não cheguei a ver.

**Mateus Alcova:** A Mari também resolveu.

**Renan Santos:** Ah,

**Mateus Alcova:** Eh,

**Renan Santos:** já tem

**Mateus Alcova:** eh, tá. Se é isso, né,

**Renan Santos:** for

**Mateus Alcova:** Mari? Se não me engano, eh, pós, eh, pós processando dados ali já vai refletir na hub também. Essa é a dúvida, né, Renan? Eu

**Renan Santos:** isso lá. Aqui o step de contrato,

**Mateus Alcova:** veji.

**Renan Santos:** ela tem que ficar disponível num status e concluída num outro status. Daí num outro step, no caso,

**Mateus Alcova:** Ah,

**Mariana Munari Sampaio:** Так.

**Mateus Alcova:** sim.

**Renan Santos:** né?

**Mateus Alcova:** É, deu, deu.

  
  

### **00:31:57**

  

**Mateus Alcova:** Bom, sim. Eh,

**Renan Santos:** Ah,

**Mateus Alcova:** a Mari fez isso também.

**Renan Santos:** demorou, boa.

**Mariana Munari Sampaio:** Pois.

**Renan Santos:** Fechou.

**Mateus Alcova:** Aham.

**Renan Santos:** Eu vou vou dar uma olhada nisso nos testes. Então acho que a princípio não tem nenhuma pendência, tá? É só concluir essa aqui que não é blocker, a gente não tem pendência para subir na segunda, mesmo se precisar subir segunda de manhã. Já tem o que o Vini tá tocando ali, né? Eh, a os ajuste, mas aí ambos os cenários funcionam, é mais alinhar com o pessoal ali no GT teria problema, então boa,

**Vinicius Rodrigues:** Mas já tá sendo corrigido, tá? Acho que logo logo já,

**Renan Santos:** fechou.

**Gustavo Bertolino:** Eh,

**Vinicius Rodrigues:** mano.

**Gustavo Bertolino:** a correção é a questão de penciar a o a

**Renan Santos:** Descartar o

**Gustavo Bertolino:** lápis ser descartada e ter esse delay,

**Renan Santos:** link.

**Gustavo Bertolino:** né?

**Vinicius Rodrigues:** Isso vai ser reativa agora. Então quando tu pendenciar automaticamente já descarta o leite, tá? É pendenciar e rejeitar,

**Gustavo Bertolino:** Boa.

  
  

### **00:32:39**

  

**Vinicius Rodrigues:** né? Ambos vão vão fazendo.

**Renan Santos:** Isso.

**Gustavo Bertolino:** Isso ocasiona um o

**Renan Santos:** Boa. Fechou. Vou pular pra próxima também.

**Gustavo Bertolino:** descarte.

**Renan Santos:** Ronaldo já foi ali. Eh, fechamos aqui, tá? Aí queria parabenizar todo mundo aí, aproveitar, tá? A gente concluiu tudo aqui antes da data. Eh, era uma data apertada também. A gente teve que fazer correr um pouquinho aí para entregar. Eh, foi muito bom o apoio que a gente teve entre times aqui, tá? Com Prust ali, acho que funcionou bem. Eh, paraas próximas a gente pode voltar a fazer isso. Quando precisar de um apoio aqui, um apoio lá, a gente se alinhar para fazer. Acho que eh funcionou. E agora é olhar para melhorias a princípio aí, tá? Enquanto a gente define, enfim, próximas próximas datas de entrega, né? Mas aproveitar esse tempinho para colocar essas melhorias, colocar esses itens V2 que a gente marcou, coisinhas que estão pendentes ali pro fronte, precofs lá também, que a gente viu que melhora um pouquinho a experiência, não é bloco, mas melhora.

  
  

### **00:33:35**

  

**Renan Santos:** Acho que agora é o momento da gente puxar ali para ter essa, enfim, ter uma experiência melhor um pouco, tá?

**Luiz Morais:** Pessoal, sei que o horário já tá bem avançado, vou tentar ser rápido. É outra demanda que seria a próxima.

**Renan Santos:** B

**Luiz Morais:** Cross Squad também. Migração, o Guilherme já tá ventilando, migração de biometria e documentoscopia pro backs. E aí a gente tá vendo uma questão da migração pro novo fluxo da política que bate diretamente em trust. Se a gente migrar pro backf, biometria e documentoscopia ainda com fluxo antigo, da parte de vocês vai ter retrabalho?

**Gustavo Bertolino:** He.

**Luiz Morais:** A gente trouxer pro backoffice primeiro e depois deixar para depois

**Aurelio Saraiva:** Que que você quer dizer trazer pro

**Luiz Morais:** essa prazer pro

**Gustavo Bertolino:** É, é isso que eu queria entender

**Aurelio Saraiva:** backofice?

**Luiz Morais:** Bef.

**Gustavo Bertolino:** também.

**Luiz Morais:** Eh, o Guilherme, eu posso não ter 100% dessa parte do contexto, tá? Mas o Guilherme tá ventilando aparecer lá também biometria e documentoscopia para do jeito que aparece hoje o documento tão

**Gustavo Bertolino:** Mas a mas

**Luiz Morais:** estruturado.

**Renato Filippelli:** Acho que é colocar tarefas de beofice

  
  

### **00:34:46**

  

**Gustavo Bertolino:** aí seria uma tarefa de backoffice,

**Luiz Morais:** Exato. Exato.

**Gustavo Bertolino:** né?

**Luiz Morais:** E aí nós vamos mudar o fluxo da política porque eles estão usando o fluxo legado e não é por trusting. Tem o caminho antigo. Se a gente trouxer eles pro pra tarefa de backoffice, eh, fica retrabalho para vocês

**Aurelio Saraiva:** Mas a gente vai ter tarefa de backofice para biometria,

**Luiz Morais:** depois.

**Aurelio Saraiva:** tipo, vai ter vai ter grone,

**Luiz Morais:** Tu lembra?

**Aurelio Saraiva:** porque assim,

**Luiz Morais:** Tu lembra aquele que o essa parte que ainda tá sendo

**Aurelio Saraiva:** esse esse que é o ponto, né? Eh, é que só tem é que só tem tarefa de,

**Luiz Morais:** retilada

**Aurelio Saraiva:** no caso, de backoffice, né, quando a gente tem GR zone,

**Luiz Morais:** essa parte eu não tenho certeza.

**Aurelio Saraiva:** né?

**Luiz Morais:** O Guilherme tá falando sobre isso aí. E a gente levantando aquele levantou a mão, talvez ele tenha alguma informação mais

**Gustavo Akira Uekita:** é que na verdade o GR não seria nem da própria biometria,

**Luiz Morais:** atualizada.

**Aurelio Saraiva:** Угу.

**Gustavo Akira Uekita:** seria da parte da política, né?

  
  

### **00:35:38**

  

**Gustavo Akira Uekita:** Que que acontece? Eh, a ideia é fazer a mesma coisa que a gente fez em documento, eh, documentos copia de documentos não estruturados. A gente tem a política dentro de trush para eles fazerem o proxy a partir disso e a partir do grezone da política eles emitirem o emitir uma tarefa de backoffice. Essa seria a ideia. Então, a variar acionamento da política, né, por trust de GRON faz a tarefa de backof. Esse

**Renato Filippelli:** Boa. Acho que teria o ajuste no orquestrador e no back end,

**Gustavo Akira Uekita:** serio.

**Renato Filippelli:** né, para fazer essas chamadas.

**Gustavo Bertolino:** Eh,

**Luiz Morais:** Isso é o Guilherme já tá ventilando trazer essa essas demandas já como próximas.

**Aurelio Saraiva:** Tá,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** Eh,

**Aurelio Saraiva:** tá.

**Luiz Morais:** como é que tá do lado de vocês

**Aurelio Saraiva:** Eu acho que só tem que dar uma olhada com ele, ô Luiz. É, é assim,

**Luiz Morais:** aí?

**Aurelio Saraiva:** o que que o que que vai ser a tarefa de backofice de biometria, sabe? Porque, sabe, não é uma tarefa que o que o consultor, né, o analista, ele consegue resolver pro cliente, sabe?

  
  

### **00:36:38**

  

**Aurelio Saraiva:** Eh, tipo, um consultor interno aqui, ele não vai aprovar uma uma proposta aqui porque o cara não conseguiu fazer a biometria. Isso é acaba caracterizando fraude, né? Por quê? porque falhou lá na ponta e eu simplesmente eu liberei um um processo aqui, né? Eh, tipo, o máximo que a gente consegue fazer é reenviar um link paraa pessoa fazer, sabe? Então, eu acho que a gente só tem que dar uma um double check, tá? O que que a gente tá falando com tarefa de backofice relacionada à biometria, tá?

**Luiz Morais:** Boa.

**Vinicius Rodrigues:** Acho que a gente tratou esse assunto,

**Gustavo Akira Uekita:** M.

**Vinicius Rodrigues:** desculpa, com o time de risco e a gente falou sobre biometria, era justamente sobre isso.

**Luiz Morais:** Eh,

**Vinicius Rodrigues:** Quando d um gray zone com o motivo que ainda é recuperável,

**Aurelio Saraiva:** Угуm.

**Vinicius Rodrigues:** aí o cliente teria a chance de refazer a biometria. Eh, mas aí seria só para esse cenário, né? Não é qualquer grayon.

**Luiz Morais:** provavelmente eu já encerrar logo ou então dar outra chance para ele. É, mas nós não refinamos ainda.

  
  

### **00:37:33**

  

**Luiz Morais:** Eu só levantei essa questão para ver se a questão da se a gente poderia trazer eles pro backoffice antes de mudar a política pro novo fluxo. Tem algum problema para vocês? A gente teria que já mudar a política para um novo fluxo antes de trazer pro backoffice para evitar algum tipo de retrabalho ou como está separado o backoffice trabalha com as tesques, não tem problema.

**Aurelio Saraiva:** A princípio não tem problema,

**Luiz Morais:** A princípio não tem.

**Aurelio Saraiva:** não tem a tarefa, a tarefa em si,

**Luiz Morais:** Boa,

**Aurelio Saraiva:** ela tá, ela é independente ali, né, do porque assim,

**Luiz Morais:** boa.

**Aurelio Saraiva:** Porque você vai criar uma tarefa ali na no backofice, né? Mas se ela não tá conectada no orquestrador, não vai afetar nada,

**Luiz Morais:** Uhum. Boa, boa.

**Aurelio Saraiva:** né?

**Luiz Morais:** Maravilha.

**Renato Filippelli:** Ja.

**Gustavo Bertolino:** é o trigger de uma tarefa é um step de backoffice eh ser criado ali.

**Luiz Morais:** Valeu,

**Gustavo Bertolino:** E aí o final o o final de de um de uma tarefa é quando ela é aprovada ou rejeitada. E isso vai lá dentro da low application acionar a inteligência. Tá, eu tenho uma tesque aprovada ou rejeitada, eu vou atualizar o mesmo step que está que trigou essa tarefa.

  
  

### **00:38:44**

  

**Gustavo Bertolino:** Aí ele vai te pô, por exemplo, uma tarefa rejeitada, ela vai atualizar o status do step de backoffice, por exemplo. Então, seria mais basicamente esse o fluxo.

**Luiz Morais:** Isso eu não queria me estender, mas nesse caso aí tem acionamento de alguns fluxos que tem acionamento de documentoscopia manager. E aí no caso o orquestrador precisaria acionar, né? Aí nesse caso ele poderia acionar pelo fluxo legado atual quando a gente migrar para documento digital, por exemplo, usar o novo fluxo da política. provavelmente teria que ter um uma pequeno retrabalho aí, talvez,

**Gustavo Bertolino:** Eh, tá. talvez mexer nos steps ali do orquestrador e também nessa inteligência da Low Application,

**Luiz Morais:** né?

**Gustavo Bertolino:** né? Acho que o trabalho ali, o que teria mais, eu entendo que seria isso por hora, mas acho que é bom esboçar assim, fazer um desenho eh para estressar isso melhor assim, porque pr você entender como que vai ser isso,

**Luiz Morais:** Boa. Beleza. Isso nem foi refinado lá,

**Gustavo Bertolino:** tá?

**Luiz Morais:** é só para me antecipar, para ver se tem algum bloqueio aí. Quando a gente refinar, a gente vai alinhando com vocês, viu?

**Gustavo Bertolino:** Beleza,

**Luiz Morais:** Valeu.

**Gustavo Bertolino:** valeu pessoal.

**Vinicius Rodrigues:** Boa. Valeu, gente.

**Aurelio Saraiva:** Ciao.

**Mateus Alcova:** Valeu,

**Vinicius Rodrigues:** Que mais?

**Mateus Alcova:** turma,

**Gustavo Akira Uekita:** Pal No.

**Mateus Alcova:** abraço.

**Luiz Morais:** Valeu,

**Mateus Alcova:** Co?

**Luiz Morais:** pessoal. Yeah.

**Gustavo Bertolino:** Ciao.

  
  

### **A transcrição foi encerrada após 00:40:00**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
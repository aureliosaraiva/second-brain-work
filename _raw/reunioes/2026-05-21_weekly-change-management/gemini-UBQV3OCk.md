# ð Observações  

 mai. 21, 2026

## Weekly - \[Change Management\]

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Michele Santos Takagaki](mailto:michele.takagaki@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Weekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=ZGZ0dXRmZG1yNGlpb3VrOXVzNzlscjJlOHJfMjAyNjA1MjFUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?usp=drive_web&tab=t.owgb30k2dwes) 

  
  

### Resumo

Reunião de alinhamento sobre automação de tickets e rastreabilidade para conformidade SOX e fluxos operacionais.  
  
**Automação e Rastreabilidade**  
Equipe prioriza processamento de 20.000 tickets antes de ativar automação. O objetivo central é vincular PRs a demandas do Jira para auditoria.  
  
**Processos e Fluxos**  
Utilização do GitHub Analyze mantém fluxos atuais. Engenharia fará vinculos manuais temporários para garantir conformidade antes da automação plena.  
  
**Mudanças Emergenciais**  
Necessária definição de fluxos para mudanças emergenciais com níveis superiores de aprovação. Time Banking focará inicialmente nas melhorias.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Ariel Kauan\] Habilitar Automação: Concluir a limpeza dos 20000 tickets do backlog para habilitar a automação de encerramento.
  - \[Ariel Kauan\] Alinhar Fechamento Tickets: Coordenar com Rafael o melhor momento para o fechamento automático de chamados baseado no status do Pull Request.
  - \[Rodrigo Silva De Carvalho\] Compartilhar Exemplos Commits: Compartilhar no chat os exemplos de commits sem vinculação para análise.
  - \[Julia Campos Torres Lage\] Coordenar Com Rafael: Solicitar um update do progresso de Rafael e coordenar sua participação na reunião da próxima semana.
  - \[O grupo\] Definir Fluxo Aprovação: Definir fluxos de aprovação de Gestão de Mudanças considerando os tipos planejado, não planejado e emergencial.

  
  

### Detalhes

  - **Status da Atualização do Rafael**: Julia Campos Torres Lage informou que Rafael não conseguiu comparecer à reunião e não enviou uma atualização sobre as alterações que estão sendo feitas no Git. A equipe decidiu que Julia Campos Torres Lage entrará em contato com eles via chat para solicitar um status sobre o progresso das tarefas para a próxima reunião ([00:00:00](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.qfzy8c7kz9kl)).
  - **Automação de Encerramento de Backlog**: Ariel Kauan explicou que uma automação foi desenvolvida para encerrar tickets em atraso, mas ela ainda não foi habilitada pois o foco está em finalizar o tratamento de cerca de 20.000 tickets acumulados de forma faseada. Ariel Kauan mencionou que a automação funciona de forma agendada para fechar tickets sem resolução após um certo período, mas que a habilitação definitiva depende de uma conversa com Rafael para definir o momento ideal de fechamento, evitando interrupções prematuras em processos ainda em curso ([00:01:57](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.qvoy77mfxpg6)).
  - **Vinculação entre PRs e Demandas**: Rodrigo Silva De Carvalho e o restante da equipe discutiram a necessidade de garantir a rastreabilidade entre as entregas de produção e as histórias ou épicos de negócio. Embora tenha havido uma confusão inicial sobre o escopo da automação de fechamento, a equipe alinhou que o objetivo é encerrar automaticamente as histórias de negócio vinculadas a um Pull Request (PR) assim que o artefato for entregue em produção ([00:04:15](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.ncb7ow12qmw6)).
  - **Requisitos de Auditoria e Conformidade**: Ana Lucia pontuou a importância de manter a rastreabilidade para fins de auditoria, especificamente para atender aos padrões da SOX. Foi destacado que é necessário um vínculo claro entre a demanda solicitada e a entrega em produção, garantindo que a pessoa que solicita a mudança não seja a mesma que a coloca em produção. A equipe confirmou que, embora o PR contenha o contexto técnico, o vínculo com a demanda de negócio no Jira é essencial para evidências de auditoria ([00:08:22](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.lyt89uym3q68)).
  - **Processo de Fluxo de Aprovação no GitHub**: A equipe discutiu as limitações de criar novos formulários no Jira e optou por utilizar o processo existente no GitHub Analyze. Rodrigo Silva De Carvalho aceitou a necessidade de esforço manual por parte da engenharia para vincular PRs aos tickets do Jira no curto prazo, reconhecendo que essa é uma etapa necessária para garantir a rastreabilidade sem gerar atrito excessivo nos processos atuais ([00:06:25](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.jdw5ae9jm1py)) ([00:12:12](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.iil8h7qpg7dh)).
  - **Definição de "Concluído" e Validação**: O grupo debateu o momento adequado para o encerramento automático dos tickets. Julia Campos Torres Lage sugeriu o encerramento após o merge do PR, enquanto Ariel Kauan e Rodrigo Silva De Carvalho argumentaram sobre a necessidade de um período de validação após a implantação em produção para garantir a saúde da aplicação ([00:14:17](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.vdnf97cjho92)). A equipe concordou em buscar um equilíbrio para que o encerramento da demanda não impeça a capacidade de realizar rollbacks ou verificações necessárias pós-implantação ([00:17:23](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.ttr6h9vtxe1n)).
  - **Estratégias de Deployment e Foco do Time**: Rodrigo Silva De Carvalho e Ana Lucia discutiram estratégias de deploy, identificando o uso de Blue-Green deployment como um período útil para validação. A equipe decidiu focar seus esforços iniciais de melhoria de processo no fluxo de trabalho específico do time de Banking ([00:20:15](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.e47eftpb3z12)).
  - **Estratégia de Branching e Commits**: Rodrigo Silva De Carvalho clarificou que a estratégia de branch para o time de SCD será baseada em Feature Branch. Adicionalmente, foi mencionado que há uma investigação pendente sobre commits que estão sendo feitos sem as devidas labels, o que precisa ser tratado para alinhar o processo ([00:22:26](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.1jmbh99s52rf)).
  - **Gestão de Mudanças Emergenciais**: Julia Campos Torres Lage e Rodrigo Silva De Carvalho identificaram a falta de um processo claro e distinto para mudanças emergenciais em comparação com as mudanças planejadas ([00:23:35](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.tl6t7fbembzt)). Foi discutida a necessidade de definir diferentes níveis de aprovação, exigindo níveis superiores de hierarquia (como príncipes ou gerentes) para situações emergenciais, e a equipe planeja formalizar essas regras com Rafael para implementação no sistema ([00:24:39](https://docs.google.com/document/d/1-DpFBu5JYmRBkRjRISHLBbQ80zNkVoIgK81UBQV3OCk/edit?ouid=108913238464406425154#heading=h.mjzefbxft7zp)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=beW1eimdFfJ0u4N3DLA5DxIROAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 21 de mai. de 2026

## Weekly - \[Change Management\] - Transcrição

### 00:00:00

   
**Ariel Kauan:** Oi, boa tarde.  
**Rodrigo Silva De Carvalho:** E aí, pessoal?  
**Julia Campos Torres Lage:** Fala pessoal, boa  
**Rodrigo Silva De Carvalho:** Boa tarde,  
**Julia Campos Torres Lage:** tarde.  
**Ana Lucia:** Olá, tudo bom, gente?  
**Julia Campos Torres Lage:** Oi, tem o Rafael.  
**Rodrigo Silva De Carvalho:** eh  
**Julia Campos Torres Lage:** Mas tá, tá na semana de impression que eu me dei conta. Eh, o Rafa não vai conseguir não recusou o convite aqui, então acho que a gente não vai ter update dele. Mas, ô Rodrigo, deixa eu te falar. Eu mandei lá o resumo do que que a gente conversou com o Rafa. já tinha assim parte das mudanças ali dentro do do Git, ele já tava fazendo, já tava em teste lá com o pessoal e eh eu não tenho um novo update dele porque ele não mandou essa semana ainda e ele não vai entrar aqui. Acho que a gente tem que falar na próxima, mas eu dou um ping nele também no chat, se ele puder depois mandar de formar assim que que andou na parte dele lá, tá?  
**Rodrigo Silva De Carvalho:** Tá,  
**Julia Campos Torres Lage:** Eh, deixa eu ver.  
**Rodrigo Silva De Carvalho:** tem algumas, eu tinha algumas devolutivas aqui comigo aqui  
**Julia Campos Torres Lage:** É. Eh.  
**Rodrigo Silva De Carvalho:** já.  
**Julia Campos Torres Lage:** Ah, beleza.  
   
 

### 00:01:57

   
**Julia Campos Torres Lage:** Ô, Ariel, você tem algum update sobre a automação para para encerrar os tickets que estão em backlog em É o que tá  
**Ariel Kauan:** Sim,  
**Julia Campos Torres Lage:** lá.  
**Ariel Kauan:** eu fiz uma automação, não habilitei ela ainda porque primeiro eu tô matando todo aquele histórico lá, né, que tinha uns 20.000 ticket parado. Então eu tô fazendo,  
**Julia Campos Torres Lage:** Uhum.  
**Ariel Kauan:** mas eu tenho que fazer por de forma faseada. Então, assim que eu tiver com todo esse legado eh fechado, daí eu habilito a automação,  
**Julia Campos Torres Lage:** Tá  
**Ariel Kauan:** que eu não quis habilitar enquanto a gente não conversasse,  
**Julia Campos Torres Lage:** bem.  
**Ariel Kauan:** até porque eu não entendi ainda com o Rafael qual que seria o melhor momento do ticket ser  
**Rodrigo Silva De Carvalho:** M.  
**Ariel Kauan:** fechado, né? com medo de, sei lá, eu fechar o ticket, mas ainda tem algum processo lá na PR que ainda vai processar alguma informação. Então, queria deixar um tempo para isso. Para evitar isso que eu fiz foi uma automação agendada,  
**Julia Campos Torres Lage:** Так.  
**Ariel Kauan:** ela fica de tempo em tempo olhando tickets que tão a x dias sem eh criado, sem resolução e fecha, né? Então é bem simples automação, mas eu ainda tô matando o backlog ali, eu tô quase finalizando, tá?  
   
 

### 00:03:03

   
**Julia Campos Torres Lage:** Tá. Eh, a automação ela vai fechar considerando as informações que tiverem dentro da PR. Eu não  
**Ariel Kauan:** Não, o Rafael tinha dito que ele nem validaria,  
**Julia Campos Torres Lage:** lembro  
**Ariel Kauan:** né, que ele iria colocar todo o contexto no na própria PR com aquele aquele aplicativo lá, não me lembro o nome próprio.  
**Julia Campos Torres Lage:** do Git Hub na live, eu acho.  
**Ariel Kauan:** Isso. Boa.  
**Julia Campos Torres Lage:** Tá  
**Rodrigo Silva De Carvalho:** Então, mas eu fiquei na dúvida agora,  
**Ariel Kauan:** Perf.  
**Julia Campos Torres Lage:** beleza.  
**Rodrigo Silva De Carvalho:** como a gente vai automatizar o encerramento do ticket sem ser com base no vínculo dos lixos gira que estão dentro do PR?  
**Julia Campos Torres Lage:** Não é porque a hoje o ticket ele gerado de forma automática no final,  
**Ariel Kauan:** Угу.  
**Julia Campos Torres Lage:** né? Quando depois que você eh gera o PRGIA, aí ele gera um sego. Só que se todas as informações da própria por request esverem no eh no próprio PR, o git o a automação do giró encerra a tesque, mas aí as informações vão estar na prova para PR, entendeu? Tipo, a gente não vai ter o link direto, a gente não vai ter um descritivo da PR dentro da automação que fecha no gira.  
   
 

### 00:04:15

   
**Julia Campos Torres Lage:** Mas a o PR ele é gerado devido a uma o a teste do giro ela é gerado devido a um PR. Então esse é o link entre os dois,  
**Rodrigo Silva De Carvalho:** Entendi. Mas acho que a gente tá falando de coisas diferentes.  
**Julia Campos Torres Lage:** entendeu?  
**Rodrigo Silva De Carvalho:** Lembra que a gente falou sobre eu concluir uma mudança em produção e eu automaticamente fechar  
**Ariel Kauan:** Так.  
**Rodrigo Silva De Carvalho:** os cards que estavam vinculados à aquele PR, sejam elas tesques, histórias e assim por diante.  
**Julia Campos Torres Lage:** Certo. Ah, tá. É porque  
**Rodrigo Silva De Carvalho:** Você falou sobre a obrigatoriedade deles fazerem esse vínculo. O que eu tô entregando de história,  
**Julia Campos Torres Lage:** aqui  
**Rodrigo Silva De Carvalho:** eu vinculo a PR, que automaticamente vai ter a rastrabilidade de ponta a ponta. E aí, à medida que a gente aprovar essa essa PR que vai ser a nossa GMUD, ele entrega o artefato em produção e encerra esses cards.  
**Julia Campos Torres Lage:** isso é não é é isso mesmo.  
**Ariel Kauan:** Isso é isso.  
**Julia Campos Torres Lage:** Ari  
**Ariel Kauan:** As duas coisas são são a mesma. A a porque ele vai abrir o ticket e vai fechar o registro em si de todas as informações não estão tecnicamente no ticket, estão na PR, né?  
   
 

### 00:05:20

   
**Ariel Kauan:** O ticket é só o rastreio do lado da plataforma aqui do Gira mesmo, que ele vai abrir e vai fechar na sequência.  
**Rodrigo Silva De Carvalho:** Mas ele vai abrir o quê? É isso que eu não tô entendendo.  
**Ariel Kauan:** O ticket, o ticket da mud, né?  
**Rodrigo Silva De Carvalho:** Mas é por isso que eu tô falando que a gente tá falando de coisas diferentes. Esse ticket que ele vai abrir é com base na PR. O que eu tô querendo dizer são as histórias vinculadas à aquele PR. São as histórias de do negócio.  
**Ariel Kauan:** Isso.  
**Rodrigo Silva De Carvalho:** Chegou uma demanda aqui. Eu tenho uma eu tenho uma iniciativa criada, eu tenho épicos criados e eu tenho histórias criadas. Essas histórias são a entrega em PRD e elas estão vinculadas dentro de um PR. À medida que eu fechar o PR, porque eu entreguei o artefato em produção, aquelas histórias deveriam ser  
**Ariel Kauan:** Concordo.  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** encerradas.  
**Julia Campos Torres Lage:** tá.  
**Ariel Kauan:** A gente não chegou a falar sobre isso e eles não têm  
**Julia Campos Torres Lage:** É. Exato. Eh, eh, existe essa etapa,  
**Ariel Kauan:** vínculo.  
**Julia Campos Torres Lage:** mas a automação, a gente não consegue, pelo menos não hoje pensar em uma automação que consiga mapear exatamente quais histórias ou épicos eh foram sobrepr.  
   
 

### 00:06:25

   
**Julia Campos Torres Lage:** Por quê? Porque se a gente fizesse para aquele formulário do Gemut, que foi o que a gente propôs pro Rafa, daria. Mas,  
**Rodrigo Silva De Carvalho:** Mhm.  
**Julia Campos Torres Lage:** mas como a gente vai usar o GitHub Analy? A única automação que tá entrando aqui é para resolver aquele problema de gerou lá no final acabou a PR, aí gerava uma tesque, tipo, avisando da PR e aí ele ficava em  
**Ariel Kauan:** Eh, senão senão a gente vai tem como,  
**Julia Campos Torres Lage:** aberto.  
**Ariel Kauan:** mas a gente gera o esforço para pro próprio engenharia ter que tá fazendo esse vínculo, né, dizendo:  
**Julia Campos Torres Lage:** É.  
**Ariel Kauan:** "Ah, eu tô criei um PR aqui que referente esse ticket aqui, que também tem esse outro aqui, que tem esse outro aqui. Aí, beleza, depois eu faço a mágica, né? Mas a gente gera esse esforço deles estarem fazendo todo o vínculo, né?  
**Rodrigo Silva De Carvalho:** Tá, mas só para reagir esse ponto. aqui antes de passar para anal eu não vejo isso como um problema,  
**Julia Campos Torres Lage:** Oh.  
**Rodrigo Silva De Carvalho:** tá? Acho que a gente pode seguir, mas é é como deveria estar, assim, seria o suprassumo.  
   
 

### 00:07:14

   
**Rodrigo Silva De Carvalho:** Eu entreguei um artefato em produção, tô falando que aquela história ou aquele épico tá indo paraa PRD com aquela entrega e aquele card ele pode ser encerrado que ele não tem nenhuma tratativa. Se eu tiver que fazer alguma ação em cima dele, eu vou criar o novo.  
**Ariel Kauan:** Perfeito.  
**Rodrigo Silva De Carvalho:** É uma nova demanda, uma nova solicitação. Mas para uma primeira fase, para uma para um piloto, acho que não precisa ter isso. Mas tem que tá mapeado como tio D.  
**Ariel Kauan:** Concordo. Sim. seria o melhor formato.  
**Julia Campos Torres Lage:** Sim, sim. Boa. Eh,  
**Ana Lucia:** Eh,  
**Julia Campos Torres Lage:** pode falar.  
**Ana Lucia:** do conhecimento que eu tenho, gente, até com questão de auditoria externa e etc, dessas coisas, o registro que a gente tiver fazendo lugar da Gemmud, ela tem que ter o link com a demanda  
**Julia Campos Torres Lage:** Então ela ela tá não pode  
**Ana Lucia:** e tem que ter o link com a demanda. Então, todos os lugares que eu trabalhei, que a gente automatizou no processo que a gente simulava, né, a abertura da Gemud, anyway, o desenvolvedor tinha que colocar um link que é o gira, a a demanda, que é a demanda daquela entrega, porque a auditoria ela vai pegar aquilo, normalmente, o que que a auditoria faz?  
   
 

### 00:08:22

   
**Ana Lucia:** Ela pega aquilo como evidência e ela vai atrás. Quem solicitou essa demanda? Porque paraa auditoria, e é o que o Bassen, eu imagino, vai querer avaliar, é que a gente, a pessoa que está mandando paraa produção, não é a mesma que solicitou. Isso é uma coisa da SOX, muito importante, que quem manda pra produção não pode ser a pessoa que solicitou, né? Então o vínculo da demanda ela é importante e se a gente tá falando aqui que não tem, aí eu fiquei confuso e pode ser porque eu não participei das outras conversas, mas como é que a gente tá fazendo esse vínculo da demanda se aqui a gente tá falando que não tem o vínculo com a história? Aí eu me confundi um pouco. Yeah.  
**Ariel Kauan:** Bom, até aproveitando, vocês foram falando e e foi me clareando aqui um pouco, quando o pessoal cria a PR, eles vinculam a um ticket desse da solicitação, né? Então tem esse esse vínculo. Então se se você for na PR e olhar ali pelo pelo aplicativo todo o contexto de desenvolvimento e aprovação, você vai ver que tem o vínculo com aquela iniciativa, aquela demanda. Então isso existe e aí quando ela é aprovada, no caso, cria esse outro ticket que é o que eu tô automatizando só para fechar.  
   
 

### 00:09:34

   
**Ariel Kauan:** Então eu eu não tenho clareza agora, não vou me recordar se no Gira os dois estão vinculados, mas eu sei que no PR sim, no PR eles vão ter algum tipo de vínculo. Aí eu só não sei o que que seria o mais fácil se eu fazer com que eles se conversem no Gira, o ticket da solicitação e esse interno da Gemood ou no PR de teus dois.  
**Rodrigo Silva De Carvalho:** É, deveria ser um parante, né?  
**Julia Campos Torres Lage:** É,  
**Ana Lucia:** É,  
**Julia Campos Torres Lage:** deveria  
**Ana Lucia:** é que para mim isso que a gente tá falando não tem nada a ver com PR, é tudo gira. O PR é uma descrição do código, né, ali, né, de novo, os experiências que eu tive, a gente tratava isso no Gira. Então, eh, o ticket gemmude do gira, sabe qual que é a PR? Dentro do PR, da PR, tem o link do gira da demanda.  
**Ariel Kauan:** Isso.  
**Ana Lucia:** Aí eu acho que o ponto do Rodrigo é a gente a partir do momento que essa mudança, essa Gemmude entrou em produção, aquele link que tava naquela mudança ser fechado automaticamente e a gente detectar se dentro daquilo existe uma árvore de de coisas para baixo ou para cima, eu não sei a definir aí, que precisa ser fechado junto.  
**Ariel Kauan:** Perfeito. O, eu até tinha comentado de quando fosse fechar esse chamado Gemmud, ele trazer o histórico do PR, né, sendo que o Gira deveria ser o dono da verdade com a informação.  
   
 

### 00:11:01

   
**Ariel Kauan:** E aí o Rafa trouxe que era mais fácil para ele ser o GitHub. E aí até ele falou desse desse aplicativo, porque no GitHub teria todo o histórico de de aprovação e de edições. Então foi o lado que ele trouxe  
**Ana Lucia:** Mas no GitHub não tem a demanda.  
**Ariel Kauan:** até,  
**Ana Lucia:** Aqui, gente, a gente precisa do link da demanda. Aqui a gente tá falando de demanda. M.  
**Ariel Kauan:** eu tava procurando aqui enquanto isso, tá? Só para confirmar aqui. É o ticket que é criado de digemmood, que ele vem com essa sigla aqui, né? Com esse ID Chan.  
**Julia Campos Torres Lage:** M.  
**Ariel Kauan:** Eh, aqui ele traz sim. Então, eu tava na dúvida, mas ele traz. Então ele tem aqui ã o usuário, né, e ele tem o pulo e também ele tem o o item vinculado com o parental. Então ele faz sim, tá? Aí só preciso definir com eles o quando que realmente essa essa demanda pode ser fechada. O que que a gente poderia fazer? Como automatizar, né? Então, ah, em dado momento eu fecho esse chamado de gemmood e ele fecha o ticket de desenvolvimento do do analista ali, né, da engenharia ou ao contrário, né, quando o analista fecha esse ticket aqui no camb dele lá, fecha-se esse outro aqui.  
   
 

### 00:12:12

   
**Ariel Kauan:** Aí é mais uma decisão de vocês aí, né, do momento. Mas então assim, validei que os dois estão relacionado por parente.  
**Rodrigo Silva De Carvalho:** É, aí acho que só para dar um pouco de clareza para Ana Lúcia, o que a gente falou aqui, eh, primeiro a gente discutiu muito, né, sobre o modelo seria um novo formulário no Gira, que é muito padrão de todos os lugares. E a gente meio que começou a discussão enviezado por conta desse histórico. E aí não é muito uma prática dos times, isso ia gerar de fato um um uma fricção muito grande. a gente tentou olhar pro cenário que existe hoje, que é todas as aprovações dentro do próprio do Git ali usando o analyzer e como é que a gente usa o processo que tem hoje, mas garante o que a gente se comprometeu com o Bacend de conseguir fazer essa auditoria de ponto a ponto. Então,  
**Ana Lucia:** Ah,  
**Rodrigo Silva De Carvalho:** as aprovações para ir para PRD,  
**Ana Lucia:** sim.  
**Rodrigo Silva De Carvalho:** aquela que a gente falou que seria no Gira e tudo mais, não vejo o problema dela ser dentro do Git hoje, até porque boa parte das pessoas têm, né, os principa que eventualmente vão ter aprovação, eles já estão lá. Manager,  
**Ana Lucia:** Угу.  
   
 

### 00:13:15

   
**Rodrigo Silva De Carvalho:** um ou outro que talvez não tenha acesso e que vai passar a ter e que vai ter que aprovar ali. A gente falou sobre, obviamente, esse PR ter uma descrição melhor, ele tem impacto de negócio, aí é um processo que a gente vai ter que trabalhar aqui dentro. E aí o ponto que tinha ficado em aberto é todo esse ciclo, assim, como é que depois de uma entrega em PRD, com as aprovações devidas, a gente sai fechando todo esse histórico e concluindo toda aquela solicitação que tinha em aberto.  
**Ana Lucia:** Não, mas t alinhado e também as experiências que eu tive, gente, essa questão toda de aprovação e tudo era tudo no pipeline mesmo de deploy.  
**Rodrigo Silva De Carvalho:** Ja.  
**Ana Lucia:** A gente não ficava lá no gir entrando, aprovando e etc. Mas a a o meu ponto é mais nesse ciclo de voltar e fechar, né, o o girira,  
**Rodrigo Silva De Carvalho:** Sì.  
**Ana Lucia:** sei lá, eu fico com essa sensação.  
**Julia Campos Torres Lage:** Boa. É, foi assim, o cenário perfeito seria seria usar o giro. Era o que a gente queria muito, mas a gente teve umas questões.  
**Ariel Kauan:** Não,  
**Julia Campos Torres Lage:** Eh,  
**Ariel Kauan:** mas nesse ponto como como eles estão vinculados os tickets,  
**Julia Campos Torres Lage:** ô,  
   
 

### 00:14:17

   
**Ariel Kauan:** eu acho que tá tranquilo. É basicamente o Rafa decidir o que que fecha o que?  
**Julia Campos Torres Lage:** ô, ô Ariel,  
**Ariel Kauan:** E aí eu faço por aqui.  
**Julia Campos Torres Lage:** sobre isso aí eu tava pensando, eh, eu particularmente entendo que o melhor momento de ser encerrado é a automação deveria olhar para a automação deveria encerrar automaticamente o último a última tes que gerada lá, se o PR foi beijado e encerrado, ela lá encerrar aquele último ticket que gera e nisso encerrar automaticamente a tarefa que tá lá vinculada lá eh no board da pessoa. Por quê? Entendes que depois que você emergiou,  
**Ariel Kauan:** Então,  
**Julia Campos Torres Lage:** encerrou a PR, você não tem mais nada para fazer ali naquela tarefa, né?  
**Ariel Kauan:** então eu eu não sei porque eu eu não não trabalho nessa parte, mas eh depois que é mergiado igual ainda vai ter testes, validação, não?  
**Rodrigo Silva De Carvalho:** Não,  
**Julia Campos Torres Lage:** Não.  
**Rodrigo Silva De Carvalho:** essa aprovação para colocar o artefato em prd é o último step. Aprovou, foi pra produção. Aquele card tá entregue. O que pode acontecer, por exemplo, é um eventual rollback, mas o card da demanda ele não vai voltar.  
   
 

### 00:15:23

   
**Rodrigo Silva De Carvalho:** O que vai acontecer é abrir uma demanda de correção ou uma melhoria.  
**Ariel Kauan:** foi para aprovação, não. implantou,  
**Julia Campos Torres Lage:** E  
**Ariel Kauan:** não tem  
**Rodrigo Silva De Carvalho:** Não tem, mas não que entra num fluxo de validação.  
**Ariel Kauan:** validação.  
**Rodrigo Silva De Carvalho:** A validação é ali em tempo de execução. Subiu o artefato para PRD, eu tô validando se já tá OK. saúde de aplicação, se a necessidade de negócio tá com a sua completude e assim por diante.  
**Ariel Kauan:** Não,  
**Rodrigo Silva De Carvalho:** Mas isso aí,  
**Ariel Kauan:** eu é eu entendo,  
**Rodrigo Silva De Carvalho:** isso aí  
**Ariel Kauan:** é que assim, eu não sei o tempo que isso demora, né? Porque assim, eu eu fiz poucas poucos pols na vida eh eu  
**Rodrigo Silva De Carvalho:** Eh  
**Ariel Kauan:** faço ele e depois eu passo por um tempo ainda validando para ver se se deu certo o ajuste que eu fiz, né? Se o chamado já fechou, eu não contabilizo aquele tempo também que eu fiquei validando.  
**Julia Campos Torres Lage:** É, é porque assim, eh, você mandou o PR, aí ele vai passar pro X aprovações, foi todo mundo aprovado, ele vai ser mergiado o o depois que você mergiou o ambiente, assim, aplicou em produção, eh, é isso que a gente tá falando, não existe nenhuma etapa além.  
   
 

### 00:16:31

   
**Julia Campos Torres Lage:** você terminou, a PR foi executada. Aí se surgir uma nova correção, alguma demanda, ele vai gerar uma nova  
**Ariel Kauan:** Não, isso eu entendi. Isso eu entendi.  
**Julia Campos Torres Lage:** atividade.  
**Ariel Kauan:** Mas tipo, eu fiquei na dúvida na parte da validação de fato. E aqui eu tô assim, eh, eu não sou da área,  
**Julia Campos Torres Lage:** Ah,  
**Ariel Kauan:** então eu não tenho o total conhecimento,  
**Julia Campos Torres Lage:** tá.  
**Ariel Kauan:** né? Mas eu imaginava que quando subisse para pra produção ainda tinha uma validação ali.  
**Julia Campos Torres Lage:** Tá uns dias aí.  
**Ariel Kauan:** Não, não um dias, mas daqui a pouco assim eu preciso rodar esses steps aqui ou olhar o produto para ver se eu não quebrei uma outra coisa ou se ficou funcional aquilo,  
**Rodrigo Silva De Carvalho:** Mas você,  
**Ariel Kauan:** né?  
**Rodrigo Silva De Carvalho:** mas você tá correto, Ariel? Esse esse processo ele tem,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** mas a gente tá falando só do fluxo assim, isso o desdobramento dessa validação,  
**Ariel Kauan:** Vai  
**Rodrigo Silva De Carvalho:** seja ela positiva ou negativa, é uma nova demanda, ou uma correção ou uma implementação em cima da feature que já foi entregue.  
**Ana Lucia:** Mas o  
**Rodrigo Silva De Carvalho:** Não há.  
   
 

### 00:17:23

   
**Rodrigo Silva De Carvalho:** Então,  
**Ana Lucia:** RBC  
**Rodrigo Silva De Carvalho:** mas ock ele vai ser um registro dentro.  
**Ariel Kauan:** ter um débito técnico,  
**Ana Lucia:** não, não.  
**Ariel Kauan:** basicamente  
**Rodrigo Silva De Carvalho:** É,  
**Ana Lucia:** A gente tem que ter a capacidade de peguei um problema. Volta o código versão anterior.  
**Ariel Kauan:** deveria  
**Rodrigo Silva De Carvalho:** não, isso tá previsto.  
**Ana Lucia:** É.  
**Rodrigo Silva De Carvalho:** Tanto que essa essa nova esse novo modelo de GMUD vai ter previsto um plano de Hback,  
**Ariel Kauan:** Ja.  
**Rodrigo Silva De Carvalho:** o que não tinha antes.  
**Julia Campos Torres Lage:** Exat.  
**Ana Lucia:** Mas é que o plano deback tem que ser automático também,  
**Rodrigo Silva De Carvalho:** Do código.  
**Ana Lucia:** né?  
**Rodrigo Silva De Carvalho:** Vai ser exatamente o o ponto do Ariel é só com relação ao card da demanda de negócio  
**Ana Lucia:** Uhum.  
**Rodrigo Silva De Carvalho:** que foi encerrado.  
**Ana Lucia:** Mas se eu dei rollback,  
**Julia Campos Torres Lage:** É,  
**Ana Lucia:** eu não posso encerrar a demanda, né? Ela ainda tá em aberto.  
**Rodrigo Silva De Carvalho:** Hum.  
**Julia Campos Torres Lage:** na ver  
**Rodrigo Silva De Carvalho:** Aí tem  
**Ariel Kauan:** É ex deveria ser que o Rodrigo tá comentando ao inverso, né? Ele fecha a demanda antes de saber se precisa dar o Rob,  
**Julia Campos Torres Lage:** Eh  
**Rodrigo Silva De Carvalho:** esse  
**Ariel Kauan:** né?  
   
 

### 00:18:12

   
**Ariel Kauan:** É,  
**Ana Lucia:** Yeah.  
**Ariel Kauan:** basicamente entreguei e tchau. Se quebrar tu me avisa, né? Mas assim, eu não sei o negócio quanto é bom ou ruim.  
**Julia Campos Torres Lage:** é é porque eu eu vou pela mesma linha do Rodrigo assim, você entregou  
**Rodrigo Silva De Carvalho:** que aconteceria as casas é a gente encerrar. os cards, mas não encerrar a iniciativa.  
**Ariel Kauan:** E não é a mesma  
**Rodrigo Silva De Carvalho:** Não, são coisas diferentes,  
**Ariel Kauan:** coisa.  
**Rodrigo Silva De Carvalho:** mas acho que isso vai gerar muita complexidade.  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** Acho que a gente pode pensar em algo mais simples para essa primeira.  
**Julia Campos Torres Lage:** é porque o ponto de encerrar os cards, que é aquele último que é gerado quando PR fecha e não encerrar a iniciativa, que é o que tá tá vinculado ali no final que se mostrou, olha, é que manualmente a a a o, né, o a pessoa vai ter que entender se foi realmente entregue, se não tem nada rodando e aí lá e encerrar. E aí a gente pode ter um lápis de tempo se a gente passar para uma auditoria do tipo, ah, mas a sua PR foi executada, foi encerrada e tal, mas a demanda ainda ficou aberta, sei lá, três meses,  
   
 

### 00:19:21

   
**Ariel Kauan:** Não, três três meses não,  
**Julia Campos Torres Lage:** tipo,  
**Ariel Kauan:** mas tipo no mínimo algumas horas ali para me garantir,  
**Julia Campos Torres Lage:** ah, tô dando um exemplo, sabe?  
**Ariel Kauan:** né? Sim,  
**Julia Campos Torres Lage:** Mas, mas eu digo assim, no contexto algumas horas,  
**Ariel Kauan:** sim.  
**Julia Campos Torres Lage:** beleza, mas eu digo até no contexto, pensando em falhas humanas, porque a gente já tá dependendo de uma pessoa ir lá e realmente cadastrar, mapear tudo que foi feito e encerrar no tempo exato, sabe? Se a automação não fizer isso,  
**Ariel Kauan:** É,  
**Julia Campos Torres Lage:** eh,  
**Ariel Kauan:** a gente entende que na prática deveria ser,  
**Julia Campos Torres Lage:** essa é que é a minha única preocupação.  
**Ariel Kauan:** né? Deveria ter o registro, né? No momento que que a gente começa a automatizar, cada vez mais a gente agiliza as coisas, mas ao mesmo tempo a gente tá tirando a responsabilidade da pessoa documentar, descrever processo e fazer, né, o o final do step,  
**Julia Campos Torres Lage:** Exato.  
**Ariel Kauan:** né?  
**Julia Campos Torres Lage:** É, eu acho que é uma, acho que esse ponto aí realmente a gente precisa discutir com o Rafa, assim, pelo menos entender da parte dele lá que que eles entendem que seria o melhor cenário.  
   
 

### 00:20:15

   
**Julia Campos Torres Lage:** Eu particularmente entendo que de fato deveria encerrar a tesque que é gerada e automaticamente encerrar a iniciativa, mas tem essas questões de Robeck do do que Pode  
**Rodrigo Silva De Carvalho:** É, o que precisa pensar de repente é é na estratégia do deployment,  
**Julia Campos Torres Lage:** ir.  
**Rodrigo Silva De Carvalho:** porque eu não sei se para todo mundo, não sei se você sabe, Anel, se a gente tem que não é can deploy, né? É blue green, certo?  
**Ana Lucia:** Eu acho que não.  
**Rodrigo Silva De Carvalho:** Porque esse seria o período de validação. Enquanto eu tô fazendo bluegre aqui, eu tô validando.  
**Ana Lucia:** Eu acho que não tem  
**Rodrigo Silva De Carvalho:** Tem,  
**Ana Lucia:** blueg.  
**Rodrigo Silva De Carvalho:** não tem, não tem. Talvez não seja para tudo, mas tem. Acho que tem. Eu acho que o que não tem é car deploy deploy. Mas  
**Ana Lucia:** Eu acho que a gal a gente precisa confirmar,  
**Rodrigo Silva De Carvalho:** blog  
**Ana Lucia:** tá? Porque de repente tem times fazendo de forma diferente também,  
**Julia Campos Torres Lage:** О.  
**Ana Lucia:** né? E aí,  
**Rodrigo Silva De Carvalho:** pode ser.  
**Ana Lucia:** talvez aqui a gente tenha que focar primeiro no time de banking, que é para quem a gente tá colocando o processo,  
   
 

### 00:21:16

   
**Rodrigo Silva De Carvalho:** É,  
**Ana Lucia:** entender como eles estão trabalhando.  
**Rodrigo Silva De Carvalho:** mas aí acho que esse seria uma opção, entendeu, ô Ariel? Porque aí enquanto eu tô colocando no blue, eu tô validando. Isso é tempo de validação. Se eu vejo que tá tudo OK, eu transfiro pro green e aí acabou. Aí eu dou como entregue e aí eu posso encerrar.  
**Ana Lucia:** Sim.  
**Julia Campos Torres Lage:** Boa.  
**Ariel Kauan:** Perfeito.  
**Julia Campos Torres Lage:** Eh, beleza. Acho que é um ponto que a gente tem que discutir também na próxima semana. Acho que o Rap só não entrou aqui porque, enfim, sendo imperso e então acho que não conseguiu. E aí eu não, eh, tirando isso, Rodrigo, tinha um um ponto que eu coloquei meu nome e o seu, mas é particularmente acho que é uma decisão mais com você mesmo de como vai ser o fluxo de aprovação a depender do tipo de mudança para porque a gente passando isso pro Rafa, ele falou que ele eh consegue subir lá no Git Analy mais rápida, assim, ele consegue entregar mais rápido. E os outros pontos que ele pediu, um era só para ele ver aquela questão dos comitos que tava sem label, que é mais um investigativo para ver o que que tava acontecendo.  
   
 

### 00:22:26

   
**Julia Campos Torres Lage:** Então não impacta muito na nossa questão aqui. E o outro era sobre o deep dive. Aí ele realmente tava precisando para entender como ele faria os próximos steps dele  
**Rodrigo Silva De Carvalho:** Tá,  
**Julia Campos Torres Lage:** lá.  
**Rodrigo Silva De Carvalho:** eu vou colocar ali no chat, mas falando de estratégia de de de brand Eh, são estratégias diferentes para squads diferentes. Então, algumas usam trunk base, usas, outras usam featur, mas a gente vai começar por scd, que é fature brand. Então, acho que a gente pode focar nessa.  
**Julia Campos Torres Lage:** Tá  
**Rodrigo Silva De Carvalho:** E aí eu tenho alguns exemplos aqui de dos comits sem vínculo e aí eu coloco  
**Julia Campos Torres Lage:** bom.  
**Rodrigo Silva De Carvalho:** lá também.  
**Julia Campos Torres Lage:** Bom, eh, beleza. Eh, e pro fluxo de aprovação,  
**Rodrigo Silva De Carvalho:** Eu  
**Julia Campos Torres Lage:** eh, eu não até fiquei, até ia perguntar porque eu não sei, não me lembro de cabeça, na verdade, como acontece hoje pro caso de mudança emergencial, porque a mudança emergencial, na verdade, ela não passa pelo fluxo comum do GitHub, né? Não, ela não fica travada esperando uma aprovação lá. Ou eu tô enganada?  
   
 

### 00:23:35

   
**Rodrigo Silva De Carvalho:** nunca presenciei uma mudança emergencial. Para mim, todas elas estão seguindo o mesmo  
**Ana Lucia:** Eh, eu também acho que todas estão seguindo o mesmo fluxo.  
**Julia Campos Torres Lage:** Tá.  
**Ana Lucia:** Depende de alguém aprovar.  
**Rodrigo Silva De Carvalho:** fluxo.  
**Ana Lucia:** E aí se é tipo 10 da noite, a gente tem que ficar aqui nem louco, ligando para Deus e o mundo para ver se alguém atende para aprovar.  
**Julia Campos Torres Lage:** Nossa. Eh, não é, eu tô até abrindo aqui  
**Ana Lucia:** Já se disso porque às vezes  
**Julia Campos Torres Lage:** rapidinho.  
**Rodrigo Silva De Carvalho:** Mas  
**Ana Lucia:** acontece de eu receber uma mensagem, não, você tem o telefone de alguém porque precisa subir um negócio aqui.  
**Rodrigo Silva De Carvalho:** o  
**Ana Lucia:** S.  
**Julia Campos Torres Lage:** Nossa. É, é porque quando eu olhei para eh quando eu aprovei, né, publiquei, na verdade, a política de gestão de mudanças, a emergencial a assim existia, existe um risco exatamente por ela não teoricamente não passar pelo fluxo das outras planejadas, enfim. Mas eh tô procurando aqui para ver se a gente tem um fluxo de aprovação diferente, mas acho que  
**Rodrigo Silva De Carvalho:** Mas eu poderia sugerir um fluxo de aprovação, Júlia.  
   
 

### 00:24:39

   
**Julia Campos Torres Lage:** não.  
**Rodrigo Silva De Carvalho:** Aí a gente traz pro pro fórum aqui e inclusive avalia impacto, mas assim, acho que deveria ter um fluxo de aprovação dependendo do tipo de mudanças. Se ainda não tem,  
**Julia Campos Torres Lage:** É, não.  
**Rodrigo Silva De Carvalho:** acho ali.  
**Julia Campos Torres Lage:** Sim, sim, eu concordo. É por isso que eu perguntei, que eu não sei se era esse o contexto hoje, mas assim, eh, também acho que tem que ter e seria de uma forma pensando que, por exemplo, planejada o risco sendo baixo, né? Porque é uma mudança já pensada, ela ter ali uma aprovação mais simples, sei lá, um par, né? E a não planejada a gente ter um par e um nível a mais. E aí é emergencial a gente exigir um um nível superior, assim, um príncipe, um um manager. Aí a gente defini, só tem que pensar nisso certinho e passar pro Rafa, porque é com base nisso que ele vai cadastrar lá no Git. Aí a minha dúvida, na verdade também sobre isso é que é um ponto que ele que vai saber se hoje a gente tiver falando, se hoje o nosso fluxo de aprovação for diferente para alguma delas do que o que a gente sugerir, por exemplo, ah, hoje a emergencial não tem aprovação, aí vai passar a ter. Aí tem que ver o quanto ele ele consegue aplicar isso nesse momento a considerar todas aquelas questões de mudança do processo que ele trouxe,  
**Rodrigo Silva De Carvalho:** Угуm.  
**Julia Campos Torres Lage:** sabe? É só um ponto pra gente lembrar aqui. Mas beleza. Eh, beleza. Acho que funciona você mandar no chat. Eh, se eu, se a gente vê ali que ele não eh não visualizar ou a gente não movimentar aquele chat ali na próxima semana, eu dou um ping para ver se se eles conseguem de fato participar dessa agenda na próxima semana pra gente conseguir fechar o que tá pendendo.  
**Rodrigo Silva De Carvalho:** Tá bom. com minutos.  
**Julia Campos Torres Lage:** Tá bom. Beleza. É isso, pessoal.  
**Ana Lucia:** Valeu, gente.  
**Julia Campos Torres Lage:** Obrigadinho.  
**Ana Lucia:** Beijo.  
**Ariel Kauan:** Valeu,  
**Ana Lucia:** Tchau.  
**Ariel Kauan:** gente. Boa tarde. Próimo.  
   
 

### A transcrição foi encerrada após 00:26:41

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
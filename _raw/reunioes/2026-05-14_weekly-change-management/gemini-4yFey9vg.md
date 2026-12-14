# ð Observações  

 mai. 14, 2026

## Weekly - \[Change Management\]

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Rafael Leonardo](mailto:rafael.leonardo@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Michele Santos Takagaki](mailto:michele.takagaki@creditas.com)

Anexos [Weekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=ZGZ0dXRmZG1yNGlpb3VrOXVzNzlscjJlOHJfMjAyNjA1MTRUMTkwMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?usp=drive_web&tab=t.nbsj5jbg97h6) 

  
  

### Resumo

Reunião de status abordou automações de governança e estratégias de conformidade com alinhamento de processos técnicos.  
  
**Implementações Técnicas Recentes**  
Implementação do RBAC Plan no Pull Request Analyzer foi concluída e aguarda revisão. Projeto de Brand Protection Rules como código iniciou alinhamento inicial.  
  
**Governança e Auditoria**  
Decidido focar a governança no Pull Request Analyzer em vez de integrar com Jira. Equipe priorizará o fechamento de 30000 tickets de legado.  
  
**Padronização de Fluxos**  
Definida a obrigatoriedade de categorização para merges de Pull Requests. Investigação de commits sem labels será conduzida após análise de exemplos específicos.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Julia Campos Torres Lage, Rodrigo\] Fechar Matriz: Fechar conversa com Rodrigo sobre matriz de aprovação e níveis. Determinar tipos de mudanças (planejada, não planejada, emergencial).
  - \[Julia Campos Torres Lage\] Cobrar Rodrigo: Cobrar Rodrigo sobre o deep dive nos times relacionado à estratégia de branch. Fazer o follow-up ao enviar o update de status.
  - \[Ariel Kauan\] Implementar Automação: Desenvolver automação simples para fechar tickets automaticamente. Matar o backlog existente de 30000 tickets.
  - \[Rodrigo\] Compartilhar Exemplos: Mandar 2 ou 3 exemplos de casos de commits sem label (fix, bug, fit) para investigação. Julia irá solicitar os exemplos no update de status.
  - \[Rafael Leonardo\] Investigar Commits: Investigar casos de commits sem a devida categorização/label. Focar nos 2 ou 3 exemplos que serão fornecidos.
  - \[Julia Campos Torres Lage\] Agendar Reunião: Verificar com Rodrigo para puxar uma próxima reunião rápida na próxima semana. Discutir as evoluções alcançadas.

  
  

### Detalhes

  - **Implementação do RBAC Plan no Pull Request Analyzer**: Rafael Leonardo informou que a implementação para realizar a aplicação do arquivo "RBAC plan" no "Pull Request Analyzer" está concluída e aguarda a revisão do código pela equipe. Foi disponibilizada uma opção para que os times definam se o plano se aplica ou se preferem defini-lo em linha (in line) ([00:00:00](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.utnnwvxs9z0x)).
  - **Projeto de Brand Protection Rules como Código**: Rafael Leonardo mencionou ter realizado uma reunião com Mateus, Will, Ítalo e o time de Foundation para tratar de um projeto que garantirá que as "Brand Protection Rules" e o código sejam mantidos como código. O alinhamento inicial sobre a ferramenta a ser utilizada está finalizado, e Rafael Leonardo pretende avançar com o projeto ao longo da próxima semana ([00:00:00](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.utnnwvxs9z0x)).
  - **Alinhamento da Matriz de Aprovação e Estratégia de Branching**: Rafael Leonardo solicitou um alinhamento com Rodrigo sobre a matriz de aprovação, abrangendo as categorias de mudanças planejadas, não planejadas e emergenciais. A discussão inclui a necessidade de realizar um "deep dive" nos times, visto que alterações estão sendo realizadas na branch de desenvolvimento e enviadas apenas para a branch default, sendo necessário avaliar a eficácia dessa prática versus o uso de branches por funcionalidade para fins de aplicação de normas. Julia Campos Torres Lage comprometeu-se a tratar desse assunto com Rodrigo e fornecer um retorno na próxima semana ([00:09:26](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.d6jo8kk1hwff)).
  - **Planejamento da Automação de Cards**: Ariel Kauan atualizou sobre a automação para fechar tickets automaticamente, informando que o desenvolvimento ainda não começou, mas que planeja concluir a tarefa até a próxima reunião. O objetivo inicial é encerrar um backlog de aproximadamente 30.000 tickets abertos ([00:10:48](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.44repq392pit)).
  - **Governança de Auditoria e Integração**: Ariel Kauan e Rafael Leonardo discutiram a possibilidade de integrar informações do "Pull Request" aos tickets do Jira para fins de auditoria. Rafael Leonardo argumentou que é mais eficaz gerenciar essa governança dentro do "Pull Request Analyzer", garantindo que a descrição e o "code review" mais recentes correspondam à última versão do código, em vez de criar uma integração complexa com o Jira. Julia Campos Torres Lage confirmou o consenso de focar no fechamento do legado e na automação a partir de agora ([00:11:57](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.nz8rpc3ang62)).
  - **Categorização de Requisições e Investigação de Labels**: Rafael Leonardo esclareceu que toda requisição exige a execução do "Pull Request Analyzer" para ser mesclada, devendo estar categorizada como planejada (exige peer review), não planejada (exige review de liderança) ou emergencial (dispensa review). Sobre os números expressivos de "commits" sem labels de "fix", "bug" ou "feat", Rafael Leonardo solicitou que dois ou três casos sejam compartilhados para que seja possível realizar uma investigação direcionada. Julia Campos Torres Lage confirmou que solicitará esses exemplos a Rodrigo ([00:14:17](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.l5050e6yquut)).
  - **Canais de Comunicação e Próximas Atualizações**: Julia Campos Torres Lage sugeriu utilizar o canal oficial de "change management" para manter a visibilidade do progresso das melhorias, garantindo que a equipe, incluindo Lua, acompanhe o status das implementações. As partes concordaram em manter a comunicação ativa e compartilhar atualizações relevantes conforme o progresso dos trabalhos ([00:15:35](https://docs.google.com/document/d/1BWrEjVBnfSt0_SocpaVNBR6384DE9QoPZoN4yFey9vg/edit?ouid=108913238464406425154#heading=h.3prjj65iajap)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1cE0qoDuUtAIwxKGDO6yDxIROAIIigIgABgBCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de mai. de 2026

## Weekly - \[Change Management\] - Transcrição

### 00:00:00

   
**Rafael Leonardo:** Opa, e jovem, tudo bom?  
**Julia Campos Torres Lage:** Ei, Rafa, como é que você tá?  
**Rafael Leonardo:** Eu tô bom, pô. Eu tive um contratempo, eu vou ter que sair para uma outra reunião, mas eu tenho updates para trazer sobre as coisinhas que eu tinha me comprometido na semana  
**Julia Campos Torres Lage:** Uhum.  
**Rafael Leonardo:** passada.  
**Julia Campos Torres Lage:** Boa.  
**Rafael Leonardo:** Eh, positivos, na grande maioria deles. Deixa eu abririnha aqui.  
**Julia Campos Torres Lage:** quiser.  
**Rafael Leonardo:** Eh, vamos lá. A, eh, pô, sobre o P request analyzer conseguindo fazer enforcement de um arquivo hbackplan.  
**Julia Campos Torres Lage:** Mm.  
**Rafael Leonardo:** E aí tem uma opção, né, dos times poderem ou falar que o HBEC plan MD se aplica ou definir em line um Hback Plan. Eh, pô, a implementação foi feita, eu só tô esperando o code review do time,  
**Julia Campos Torres Lage:** Tá bom.  
**Rafael Leonardo:** mas pô, deu para fazer. Eh, daí o outro ponto é sobre, cadê? Ah, ah, eu misturei um monte de coisa. Eh, eu tive uma reunião agora com o Mateus, com o Will, com o Ítalo e com o time de Foundation sobre um projeto que vai fazer com que a gente consiga garantir que Brand Protection Rules e Code sejam mantidos como código.  
   
 

### 00:09:26

   
**Julia Campos Torres Lage:** Tá.  
**Rafael Leonardo:** Então isso eu pretendo rolar o ao longo da próxima semana, mas o primeiro passo que era ter alinhamento em relação a qual ferramenta a gente vai usar e como isso vai acontecer, tá feito. Eh, e aí, ah, o último ponto, eh, bom, é, esses eram os dois principais, tipo, a lógica do enforcement do RBC plan aí, a seleção do se aplica, não se aplica tá feito.  
**Julia Campos Torres Lage:** M.  
**Rafael Leonardo:** Eh, esperando o review, ainda não não tá valendo, mas tá feito. E aí a gente já escolheu o projeto que a gente vai usar para poder garantir quantidade mínima de code review e  
**Julia Campos Torres Lage:** Tá,  
**Rafael Leonardo:** esse tipo de coisa. Eh, o que que eu preciso?  
**Julia Campos Torres Lage:** tá.  
**Rafael Leonardo:** Eu preciso daquele papo que ia rolar eh entre você e o Rodrigo sobre matriz de aprovação e putz, planejada, não planejada, emergencial. Eh, quando isso deveria acontecer? Eu preciso desse update? Eh, pô, o Rodrigo tinha ficado de fazer um deep dive nos times,  
**Julia Campos Torres Lage:** Tá.  
**Rafael Leonardo:** porque hoje a galera vai encavando alteração em branch de desenvolvimento e depois manda uma p request só paraa branch default. A, e aí a gente tava discutindo sobre isso versus uma branch por feature contra branch de default, pô, que seria melhor do ponto de vista de de enforcement.  
   
 

### 00:10:48

   
**Rafael Leonardo:** Eh, ele tinha ficado de voltar com isso, preciso saber como é que isso avançou. E aí tinha o lance do da automação que o Ariel ia fazer para fechar cards automaticamente. Essa eu não sei como ficou, mas enfim. Eh, a gente precisava olhar também. Eh, e aí, mas esses foram os progressos que eu tive.  
**Julia Campos Torres Lage:** Eh, do Rodrigo, eu não de fato não consegui sentar com ele, mas isso eu consigo fechar com ele até de forma assim, que acho que não é tão trabalhoso e eu me comprometeria a fechar com ele nessa próxima semana pra gente te dar esse retorno de quais tipos de mudanças tem que ter, quais níveis de aprovação. Planejar, não, planejado emergencial. sobre o update dele, eu na hora que eu mandar o o update dos status, eu faço o arroba dele lá cobrando se ele conseguiu ter o alinhamento com o pessoal ou não. E sobre a automação do Oriel, Orel tá aqui, mas eu acredito que a gente ainda não esteja eh desenvolvendo sobre essa automação de fechar automaticamente, mas Oriel pode me corrigir e atualizar a gente assim se já tá previsto isso para algum próximo sprint ou como que tá isso para isso?  
**Ariel Kauan:** Oi, gente, boa tarde.  
   
 

### 00:11:57

   
**Ariel Kauan:** Eh, não, ainda não desenvolvi, não coloquei no meu planejamento também. Tô tô meio atolado aqui, mas não é nada complexo de ser feito, então posso planejar paraa próxima reunião já ter eh pelo menos matar aquele backlog todo, né,  
**Julia Campos Torres Lage:** Isso.  
**Ariel Kauan:** que tem os acho que 30.000 tickets lá que tão que tão aberto e fazer uma automação simples para encerrar aí. Eh, essa de encerrar, eu não sei se seria já fazer fazer ela simples só para ela fechar o ticket de fato ou se a gente já tentaria talvez pegar alguma informação do do PR ou alguma coisa assim lá do GitHub. Aí até o o Rafa pode também trazer algum alguma questão aí que porque o que a gente  
**Julia Campos Torres Lage:** О.  
**Ariel Kauan:** tinha comentado no passado, Rafa, bem no início, né, nas primeiras reuniões ali, de talvez pegar alguma informação do do PR e levar pro ticket pensando no ah, e se o ticket não tiver informações suficiente, se a pessoa aprovou uma coisa e foi outra executada, editou o PR depois, algo, qualquer outra questão, o ticket teria um contexto, né? Então,  
**Rafael Leonardo:** É isso tudo,  
**Ariel Kauan:** paraa  
**Rafael Leonardo:** isso tudo me parece fazer mais sentido governar do lado do Purquest com Purquest  
**Ariel Kauan:** auditoria  
   
 

### 00:13:12

   
**Rafael Leonardo:** Analyer, porque eu consigo ir lá e dar um update final no ticket, mas garantindo que o a última descrição e o último code review que foi feito foi feito na última versão do código e que o código tem relação com que tá na ISO, por exemplo. Tipo, é mais fácil fazer isso do lado do PQ Quest Analyer do que pensar numa integração do Gira com o contexto do P request, que hoje eh tá mais  
**Ariel Kauan:** Uhum. Tá bom.  
**Rafael Leonardo:** distante esses  
**Ariel Kauan:** Vamos.  
**Julia Campos Torres Lage:** Isso.  
**Ariel Kauan:** Perfeito.  
**Julia Campos Torres Lage:** Beleza.  
**Ariel Kauan:** Eh,  
**Julia Campos Torres Lage:** Ah,  
**Ariel Kauan:** não sei.  
**Rafael Leonardo:** pontos porque eu não tava olhando para esses Boa.  
**Julia Campos Torres Lage:** eu  
**Rafael Leonardo:** Eu tô anotando esses pontos porque eu não tava olhando para eles ainda,  
**Ariel Kauan:** Oi.  
**Rafael Leonardo:** mas eh isso a gente falado como evoluções futuras, né?  
**Ariel Kauan:** Isso. É, a gente tinha pensado bem de no princípio porque foi comentado de,  
**Julia Campos Torres Lage:** Uhum.  
**Ariel Kauan:** ah, e pensando na auditoria, né? a pessoa vai pedir o ticket e no ticket não vai ter informações suficiente, né? Mas se no PR junto com com essa aplicação aí você conseguir suprir, tá ótimo.  
**Julia Campos Torres Lage:** Isso aí a gente só tem que fechar o legado e e a automação a partir daqui paraa  
   
 

### 00:14:17

   
**Ariel Kauan:** É isso. Isso aí vai  
**Julia Campos Torres Lage:** frente fechar o que acontecer, mas não necessariamente precisa trazer o histórico.  
**Ariel Kauan:** tranquilo. Pra próxima reunião vai estar feito os dois.  
**Julia Campos Torres Lage:** Eh, beleza, Rafa. Uma última dúvida eh que eu talvez você tenha falado, eu só me embolei aqui eh sobre a parte que tinha algum tipo lá  
**Rafael Leonardo:** Boh,  
**Julia Campos Torres Lage:** de requisição que não tava como obrigatório ter o label. Eh, você falou que ia só investigar. Tô perguntando a título de curiosidade se chegou nesse da nessa informação.  
**Rafael Leonardo:** eu cheguei, na verdade, eh, Eh, toda requisição deveria ter o a execução do quick question analiser para ser mergeada e toda execução precisa ter uma de três tipos de categoria. Planejada, que só precisa ter peer review, não planejada, que precisa de review de liderança e emergencial que não precisa de review.  
**Julia Campos Torres Lage:** Tá. Mas em relação, por exemplo, à aquele número dos commissions que não tinha nenhuma label de fix, bug, fit, que era um número  
**Rafael Leonardo:** Cara, não vi.  
**Julia Campos Torres Lage:** expressivo.  
**Rafael Leonardo:** Eh, eu precisava, se vocês puderem compartilhar, de pelo menos uns dois ou três casos,  
**Julia Campos Torres Lage:** Ah, tá boa.  
   
 

### 00:15:35

   
**Rafael Leonardo:** eh, para eu conseguir olhar de forma  
**Julia Campos Torres Lage:** Eu peço o eu peço o Rodrigo,  
**Rafael Leonardo:** direcionada.  
**Julia Campos Torres Lage:** mas assim, isso não interfere no nosso plano de melhorias aqui. Isso é mais um legado pra gente saber se tem algum problema no meio do caminho. Eh, como foi ele que extraiu, né, por causa do nível de acesso, aí eu eu nos updates aqui eu peço ele para te mandar alguns exemplos para você poder investigar mais, mas era só para saber, tá bom? Eh, beleza. Eh, se no decorrer da semana, antes da gente ter um próximo papo, tiver algum update assim relevante ou a gente já tiver feito, por exemplo, a, né, a implementação oficial dessas melhorias, não vejo problema da gente manter isso dentro de um chat. Existe o canal oficial que a gente tá falando sobre change manager, mas acho que você até tá lá, Rafa. Eh, a gente pode usar ele até paraa própria na Lua ter visibilidade também do de que pack tá, apesar do Rodrigo tá levando. E aí assim, eu vou ver com o Rodrigo se a gente puxou o próximo pra semana que vem rapidinho também para ver o que que evoluiu. Mas a gente nada impede a gente de dar um update assim que ele falar: "Gente, isso aqui tá implementado, isso aqui não tá, temos X considerações e tal". Tá bom?  
**Rafael Leonardo:** Boa.  
**Julia Campos Torres Lage:** Muitíssimo obrigado.  
**Rafael Leonardo:** Perfeito.  
**Julia Campos Torres Lage:** Eh, e qualquer coisa eu te chamo.  
**Rafael Leonardo:** Demorou.  
**Julia Campos Torres Lage:** Tamos junto. Valeu, pessoal.  
**Ariel Kauan:** Valeu, gente.  
**Rafael Leonardo:** Valeu, Ciao.  
**Ariel Kauan:** Até mais. M.  
   
 

### A transcrição foi encerrada após 00:17:06

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# ð Observações  

 abr. 30, 2026

## Biweekly - \[Change Management\]

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Idamar Bochnia](mailto:idamar.bochnia@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Michele Santos Takagaki](mailto:michele.takagaki@creditas.com) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com)

Anexos [Biweekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=NjZmYmYwc2Q2c2kwOXM2aXE1dGw4cTdwOGVfMjAyNjA0MzBUMjAzMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?usp=drive_web&tab=t.o0nxbais7gr) 

  
  

### Resumo

Discussão sobre fluxo de implementação, levantamento de dados de repositórios e alinhamento com a auditoria interna.  
  
**Análise do fluxo SCD**  
Identificou-se risco de gargalo com 150 Pull Requests mensais. Decidiu-se padronizar a proteção de repositórios sem Code Owners.  
  
**Auditoria e métricas**  
Discordâncias sobre o número de repositórios ativos exigem revalidação de dados. Pendências de auditoria serão mitigadas até o final de junho.

  
  

### Próximas etapas

  - \[Rodrigo Silva De Carvalho\] Levantar Dados SCD: Obter número oficial repositórios ativos SCD. Detalhar fluxo aprovação configurado, confirmando Code Owner automático/ativo. Compartilhar dados levantados até meio-dia de segunda-feira.
  - \[Julia Campos Torres Lage\] Criar Documento Visual: Montar documento visual page com dados levantados. Integrar fluxo definido, incluindo possíveis automações do Git.
  - \[Julia Campos Torres Lage\] Agendar Reunião: Marcar reunião com Foundation (Rafa Léo, Zanon, Aurélio). Apresentar novo fluxo, discutir implementação até quinta-feira.
  - \[Rodrigo Silva De Carvalho\] Compartilhar Auditoria: Enviar planilha de auditoria interna de itens de acesso. Incluir o relatório planilhado pelo time de auditoria e Ivan.

  
  

### Detalhes

  - **Atualização sobre o Fluxo de Implementação**: Julia Campos Torres Lage atualizou Ariel Kauan sobre o desejo de implementar um fluxo previamente discutido, informando que conversou com Matheus Coaída para verificar a possibilidade de abordar o assunto com a equipe de Foundation ([00:00:00](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.frlipeqtxfos)). Foi levantada a preocupação sobre o risco de travar o processo em um \*Pull Request\* (PR) crítico, considerando o alto volume de aproximadamente 150 PRs por mês nos últimos seis meses se o fluxo fosse aplicado a tudo que é SCD ([00:04:08](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.qrryj12ko0h2)).
  - **Levantamento de Repositórios e Limitações de Acesso**: Foi realizado um levantamento sobre repositórios com aprovação definida (por tipo de \*label\*, como \*bug\* ou \*feature\*) e verificou-se o número de repositórios com e sem \*Code Owners\* (C.O.s), mas Julia Campos Torres Lage expressou dúvidas sobre a precisão desses dados devido a limitações de acesso ([00:04:08](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.qrryj12ko0h2)). Ela identificou 64 repositórios SCD ativos, sendo que 24 deles não possuem \*Code Owners\* definidos, o que permite o \*merge\* em produção sem dependência de aprovação ([00:06:40](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.2zeg8collz0l)). Julia Campos Torres Lage acredita que seus dados podem não ser 100% reais, pois seu acesso ao Git não fornece detalhes sobre as configurações de proteção, apenas que a proteção está habilitada ([00:04:08](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.qrryj12ko0h2)) ([00:07:47](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.xnu79exw5ol5)).
  - **Diferenças nos Dados de Repositórios SCD**: Rodrigo Silva De Carvalho achou que o número de 64 repositórios ativos de SCD era muito alto ([00:06:40](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.2zeg8collz0l)). Ariel Kauan sugeriu que poderiam ser códigos antigos que não foram excluídos ([00:07:47](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.xnu79exw5ol5)). Julia Campos Torres Lage notou que seus números diferiam do levantamento anterior de Rodrigo Silva De Carvalho, reiterando a necessidade de revalidação dos dados ([00:06:40](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.2zeg8collz0l)).
  - **Plano de Ação e Coleta de Dados Detalhados**: Julia Campos Torres Lage solicitou que Rodrigo Silva De Carvalho fizesse um levantamento mais detalhado sobre os repositórios SCD, incluindo o número oficial de repositórios ativos e o que está configurado como fluxo de aprovação. O objetivo é estruturar um \*pitch\* para a equipe de Foundation que defina quantos repositórios ativos existem, quantos não têm proteção e qual tipo de \*label\* faz sentido para uma aprovação mais robusta ([00:08:37](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.1xk94jzcdyju)) ([00:13:55](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.ujg6lbe8iqhb)). Rodrigo Silva De Carvalho se comprometeu a compartilhar essas informações até o meio-dia de segunda-feira, permitindo que Julia Campos Torres Lage prepare a apresentação ([00:12:59](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.dfsy383hgpg3)) ([00:14:55](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.8ai1ohezq19d)).
  - **Discussão sobre Aprovação Automática de Code Owners**: Julia Campos Torres Lage levantou a questão se a abertura de um PR dispara automaticamente a aprovação dos \*Code Owners\*. Rodrigo Silva De Carvalho acredita que sim para quem tem C.O.s, mas não tem certeza sobre o canal de notificação. Ariel Kauan relatou que, em experiências anteriores, ele não recebeu notificação automática e precisou do link do PR para acessar e aprovar ([00:09:47](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.g1yrfmh9ifir)).
  - **Análise do Fluxo de Rollback no GitHub**: Julia Campos Torres Lage questionou o motivo de não utilizarem a opção de \*revert\* do GitHub para simplificar o processo de \*rollback\*. Rodrigo Silva De Carvalho explicou que o ideal de um fluxo de \*rollback\* não é apenas reverter o código na \*branch\*, mas sim retornar a imagem para o \*pod\* anterior ([00:10:53](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.u753wy9np8u7)). O cenário ideal envolveria o \*rollback\* do artefato em PRD e, em seguida, um \*revert\* na \*branch\* \`master\` para refletir o código anterior ([00:12:01](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.snbmwosfxgnp)).
  - **Próximos Passos e Contato com a Equipe de Foundation**: Com os dados esperados de Rodrigo Silva De Carvalho, Julia Campos Torres Lage planeja montar o material visual e buscar uma reunião com a equipe de Foundation até, no máximo, quinta-feira. Rodrigo Silva De Carvalho sugeriu incluir Rafa Léo, Zanon e Aurélio nas discussões iniciais de Foundation, pois eles podem fornecer direcionamentos importantes para agilizar o processo ([00:12:59](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.dfsy383hgpg3)) ([00:14:55](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.8ai1ohezq19d)).
  - **Status da Revisão de Acesso e Auditoria Interna**: Ariel Kauan perguntou sobre o prazo de entrega, que é o final de junho. Julia Campos Torres Lage perguntou sobre o status de outras melhorias de acesso e restrição mencionadas em relatórios de auditoria. Rodrigo Silva De Carvalho respondeu que algumas questões, como versionamento de ambiente e restrição de quem coloca artefatos em PRD (sendo feito por um usuário de serviço), já estão cobertas ([00:16:52](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.quz40jhgoyl4)). A equipe de auditoria interna planilhou os itens pendentes, e o time de Rodrigo Silva De Carvalho, com o auxílio de Ivan, irá coletar evidências para 30-40 itens na primeira semana de maio e trabalhar nos itens restantes até o final de junho ([00:17:46](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.5yculg6tu8on)).
  - **Compartilhamento de Documento de Auditoria**: Rodrigo Silva De Carvalho compartilhou o documento de auditoria com Julia Campos Torres Lage para que ela possa visualizar o escopo completo das pendências ([00:17:46](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.5yculg6tu8on)). Ela expressou interesse em entender o fluxo total, pois estava focada apenas na parte do Gemud ([00:18:34](https://docs.google.com/document/d/1lZ-WzzdX9hTwRLXpYeWFCUGCHrN0-WHBs1Cwzbu2K4c/edit?ouid=108913238464406425154#heading=h.uoy0e9drflli)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=smz3CTqmAfBdYLHuC_jGDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 30 de abr. de 2026

## Biweekly - \[Change Management\] - Transcrição

### 00:00:00

   
**Ariel Kauan:** Oi, boa tarde.  
**Julia Campos Torres Lage:** E Ariel, tá joia?  
**Ariel Kauan:** Tudo bem? E por aí?  
**Julia Campos Torres Lage:** Tudo bem? Querendo, tô querendo cestar semestar, tá?  
**Ariel Kauan:** Uhum.  
**Julia Campos Torres Lage:** Cançada já hoje.  
**Ariel Kauan:** Éigo mesmo.  
**Julia Campos Torres Lage:** Semana da punk.  
**Rodrigo Silva De Carvalho:** Olá,  
**Julia Campos Torres Lage:** Ei, Rodrigo,  
**Rodrigo Silva De Carvalho:** tudo bem?  
**Julia Campos Torres Lage:** boa tarde.  
**Rodrigo Silva De Carvalho:** Cheguei atrasado, mas  
**Ariel Kauan:** Boa tarde,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** cheguei.  
**Julia Campos Torres Lage:** tá perdoado. 5:30 da tarde nosso tictec já tá pedindo socorro já, né?  
**Rodrigo Silva De Carvalho:** Batendo Biela. Já temos boas  
**Julia Campos Torres Lage:** Ai, foi até bom Ariel entrar.  
**Rodrigo Silva De Carvalho:** notícias.  
**Julia Campos Torres Lage:** ou então Ariel, te atualizar aqui do da história que nós estamos seguindo. Eh, a gente quer, né, implementar aquele fluxo mesmo que a gente conversou aquele dia. Eu só passei com o Mateus Coaída para ver se a gente já podia aí eh, enfim, abordar isso com o time de Foundation. E aí eles levantaram algumas preocupações que é relevante mesmo da gente entender um pouco mais assim onde a gente realmente deveria implementar esse fluxo a depender do tipo de PR.  
   
 

### 00:04:08

   
**Julia Campos Torres Lage:** Então a gente fez um levantamento ali por tipo de label, né? Se for um bug ou se for uma uma feature, enfim. E o número é bem alto, assim, considerando nos últimos seis meses, a gente tem em torno de 150 mês. Então, se a gente aplicasse para tudo que é SCD, a gente tá assumindo um risco considerável de travar o processo em algum momento, se for algum PR crítico. E esse é o último step que nós estivemos. E aí que eu fiquei de levantar umas informações. E aí, Rodrigo, que que acontece? Eu levantei como que quais e como eh são as quais repositórias a gente tem algum nível de aprovação definido. Então, qual brand ele tem, né? eh se ele tem codeers ou não. O único problema é que o meu acesso ele não me dá detalhe do que que é. Ele me fala assim: "Eh, Júlia, esse repositório tem cier habilitado, né, uma proteção ali para paraa aprovação, mas eu não consigo ver o que, como, tipo, porque eu não sou admin do Git, entendeu? Então, muito provavelmente as informações que eu levantei talvez não estejam eh não estejam 100% reais.  
   
 

### 00:05:26

   
**Julia Campos Torres Lage:** com o que deveria, sabe? Deixa eu compartilhar aqui.  
**Ariel Kauan:** até essa questão do Code Wner aí, eh, tem um uma mudança, né, que tá sendo feita ali até o pessoal de divulgado no Progitec esses dias, né, que eh ia ter uma união com a informação lá do GitHub, do GitHub não, do data Dog, né? Então eu nem sei também se ali tá atualizado de fato. Acho que os times tudo vão ter um trabalho de reestruturar os times e os coders dentro dos repositórios. Mas eh e o papo em si com o time eh que cuida do datadog eletivo até  
**Julia Campos Torres Lage:** Não, a gente não apresentou ainda nada para eles referente a esse processo.  
**Ariel Kauan:** para ver se era possível, né? Eu do último que eu que eu participei ali,  
**Julia Campos Torres Lage:** Eh,  
**Ariel Kauan:** a ideia era ver se era possível eh ter algum tipo de aprovação de forma  
**Rodrigo Silva De Carvalho:** de foundation, né?  
**Ariel Kauan:** diferente, né?  
**Julia Campos Torres Lage:** eh,  
**Rodrigo Silva De Carvalho:** Ла.  
**Julia Campos Torres Lage:** e eu até eu acabei de descobrir que eu o Claudinho sobrepôs a apresentação, mas enfim. E o meu Claudinho parou de funcionar hoje, que meus tokens foi tudo pro espaço já.  
   
 

### 00:06:40

   
**Julia Campos Torres Lage:** Aí só amanhã que eu consigo corrigir, mas dá para trazer aqui para vocês mais ou menos a visão assim, não é uma visão fechada não, mas o ponto é com toda essa análise, tipo assim, eh, do levantamento do que que já tem configurado de avaliação, né, de aprovação, pra gente saber assim, será que realmente seria necessário a gente mexer em todos esses repositórios? A gente tem 24 repositórios hoje que não tem nenhum code definido, ou seja, são repositórios que as pessoas conseguem fazer o merge ali em produção, eh, sem depender.  
**Rodrigo Silva De Carvalho:** Mas isso é só scd ou é  
**Julia Campos Torres Lage:** Isso é só SCD.  
**Rodrigo Silva De Carvalho:** geral?  
**Julia Campos Torres Lage:** Eu considerei SCD, só que no meu acesso, eu achei, se eu pegar os últimos seis meses, eu achei 188 repositórios. E desse 188 aí, descartando que tá desativado, tem eh tem 64 ativos. desse 64, 24 não tem eh coder definido, né?  
**Rodrigo Silva De Carvalho:** Tô achando muita  
**Julia Campos Torres Lage:** Então assim, então eu achei um número estranho também,  
**Rodrigo Silva De Carvalho:** coisa.  
**Julia Campos Torres Lage:** porque eu fui comparar com aquele levantamento que você fez para mim e o valor tá diferente.  
   
 

### 00:07:47

   
**Julia Campos Torres Lage:** E aí é onde eu, por isso que eu pedi para deixar essa reunião, porque eu acho que em algum momento eu tenho alguma limitação de visualização e aí talvez os dados que estão vindo para mim não são dados reais, entendeu? Porque a planilha que eu extraí, ela veio  
**Rodrigo Silva De Carvalho:** Ou pode até ou ou tá como SCD,  
**Julia Campos Torres Lage:** assim.  
**Rodrigo Silva De Carvalho:** mas deve ter repositório lá que não é necessariamente de BSP ou não foi deprecated,  
**Julia Campos Torres Lage:** Hum.  
**Rodrigo Silva De Carvalho:** né? Pode ser porque é muita coisa. 64 repositório. Tô achando muito só para  
**Ariel Kauan:** É o que eu ia dizer,  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** SCD.  
**Ariel Kauan:** é, pode ser que seja coisa antiga, né, de fato, que o pessoal não excluiu,  
**Julia Campos Torres Lage:** é aqui, olha,  
**Ariel Kauan:** né?  
**Rodrigo Silva De Carvalho:** É,  
**Julia Campos Torres Lage:** eu eu puxei aí assim, né? Ele ele só traz o nível de proteção que ele me traz. É assim, tá protegido, mas eu não sei com que como está configurado.  
**Rodrigo Silva De Carvalho:** quem são as pessoas?  
**Julia Campos Torres Lage:** É.  
**Rodrigo Silva De Carvalho:** Uhum.  
**Julia Campos Torres Lage:** E aí eu não conseguiria trazer essa visão.  
   
 

### 00:08:37

   
**Julia Campos Torres Lage:** Então se se você conseguir, Rodrigo, tipo levantar isso de uma forma mais detalhada, né, tipo segunda-feira, aí eu posso montar um page mesmo, só pra gente ter assim, a gente o que que a gente precisa levar, né, gente? Nós temos X repositórios ativos hoje dentro da SCD. desses X, temos X que não tenha proteção nenhuma e é uma preocupação e a gente precisa pensar e eles estão incluídos nesse novo fluxo. E desses que tem, o que que a gente considera ali que é relevante da gente aplicar esse fluxo com uma provação mais robusta? Porque tem coisa a depender do tipo de label que se for um bug, se for um não, até que se for um bug não, porque se for um bug, você tá corrigindo e você terminar de de arregaçar o ambiente vai resolver muito. Mas eh assim, a gente pensar qual daqueles labels eh faz sentido a gente eh aplicar isso. que aí eu quero levar um page mesmo pr pra isso que eu te confunde, sabe? Eu acho que eles vão ter um contexto sobre como é possível amarrar isso de uma forma automatizada.  
**Rodrigo Silva De Carvalho:** Eu  
**Julia Campos Torres Lage:** Por exemplo, eu sei que tem todos esses concod, mas eu não sei responder e talvez o Ariel até sai se hoje é enviado de forma automática.  
   
 

### 00:09:47

   
**Julia Campos Torres Lage:** Por exemplo, se eu abrir um PR dentro de um de um de um desses repositórios, já vai para essa aprovação automática desses code arms? Não sei.  
**Rodrigo Silva De Carvalho:** acho que para quem tem codeers, sim.  
**Julia Campos Torres Lage:** Sim.  
**Rodrigo Silva De Carvalho:** Só não sei qual é o canal que tá indo, se está ficando só como notification na conta dele dentro do Git, se ele recebe um e-mail. Eu acho que não,  
**Julia Campos Torres Lage:** Entendi.  
**Rodrigo Silva De Carvalho:** tá? Eu acho que  
**Ariel Kauan:** Eh, também não sei. Eu eu sei que eu às vezes quando a gente precisou fazer alguma coisa aqui,  
**Rodrigo Silva De Carvalho:** não.  
**Julia Campos Torres Lage:** É.  
**Ariel Kauan:** o Marlon gera algum PR e ele me coloca como como er ali para provar, eu não recebo nada. Ele me manda o link do PR, daí eu acesso e tem lá o o botãozinho para mim aprovar.  
**Rodrigo Silva De Carvalho:** É.  
**Ariel Kauan:** M.  
**Julia Campos Torres Lage:** Pois é. E aí, que que acontece? E aí a ideia é juntar tudo isso paraa gente poder eh discutir sobre o que temos, o que podemos fazer para implementar esse fluxo que a gente desenhou, que é o fluxo ideal, e pensar assim, beleza, desses, sei lá, 60 que tão ativos, se a gente implementar para 30 é um impacto muito grande.  
   
 

### 00:10:53

   
**Julia Campos Torres Lage:** Qual que é o impacto disso que ele entender? Porque muita coisa eu sei que dá para automatizar, que dá para automatizar dentro do próprio GitHub. E uma das coisas também que eu pensei, Rodrigo, é que você trouxe sobre, por exemplo, Rback, né, que é uma preocupação nossa também. Eu fiquei muito curiosa, eu já perguntei isso pro Rafa Léo, mas eu confesso que eu não lembro a resposta dele e acho que até que o cenário já mudou nesse momento. É que por que que a gente não usa a opção do revert do GitHub? Porque a gente reduziria um trabalho assim da pessoa ter que ter que revisar e igual você falou, né? Passou um 24 horas daquele RB que a gente vai ter que implementar um novo, mas se a gente tiver o reverte do GitHub ativo, ele faz automaticamente ele retorna pro último código implementado, né, se eu não tô enganada. E aí não teria esse  
**Rodrigo Silva De Carvalho:** Então, mas é é que aí a gente tem que entender o nível de auditoria que a gente quer ter, que que acontece,  
**Julia Campos Torres Lage:** cenário.  
**Rodrigo Silva De Carvalho:** que que usualmente acontece, né, quando a gente fala de entrega e quando a gente fala de um fluxo de rback. O fluxo de rollback não deveria ser voltar o código a partir da branch.  
   
 

### 00:12:01

   
**Julia Campos Torres Lage:** Hum.  
**Rodrigo Silva De Carvalho:** Deveria ser voltar a imagem para aquele pode que era a imagem anterior.  
**Julia Campos Torres Lage:** Ah, tá,  
**Rodrigo Silva De Carvalho:** Esse é essa a grande diferença.  
**Julia Campos Torres Lage:** entendi.  
**Rodrigo Silva De Carvalho:** A gente não precisa ter isso, talvez na primeira. Acho que é uma coisa que a gente tem que discutir ali com o time de foundation, mas esse seria o cenário ideal. Quando eu abrir uma requisição de mudança, eu coloco o link do meu PR,  
**Julia Campos Torres Lage:** Entendi.  
**Rodrigo Silva De Carvalho:** que é o artefato que eu tô mandando para PRD, e eu coloco o link do meu plano de Robec, ou seja, da imagem que tá lá e a e a que eu vou voltar.  
**Julia Campos Torres Lage:** Uhum.  
**Rodrigo Silva De Carvalho:** E dentro do RBEC, deveria dentro do do fluxo do pipeline, ele fazer um revert na branch para ele atualizar com o código que estava lá antes e não deixar o da master com o novo artefato que foi deploiado,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** porque isso pode acontecer também.  
**Julia Campos Torres Lage:** tá.  
**Rodrigo Silva De Carvalho:** Eu volto a imagem pro pod, beleza? Fiz rollback, ambiente estabilizado, mas aí a minha master tá com o código que eu mergiei com o novo PR, ele deveria dar o revert dentro da master também.  
   
 

### 00:12:59

   
**Rodrigo Silva De Carvalho:** Não sei se a gente vai conseguir amarrar tudo isso de novo,  
**Julia Campos Torres Lage:** Entendi.  
**Rodrigo Silva De Carvalho:** mas esse seria o o esse seria o suprassumo,  
**Julia Campos Torres Lage:** Tá.  
**Rodrigo Silva De Carvalho:** né?  
**Julia Campos Torres Lage:** Não, beleza. E aí, eh, e aí, enfim, eu fiquei, eh, desde ontem, né, tentando levantar esse dados. Eu fiz um monte de cruzamento de informações aqui para ter certeza que a visualização que eu tava tendo de fato é porque eu tenho uma limitação do acesso mesmo. Não, não tem jeito.  
**Rodrigo Silva De Carvalho:** Uhum.  
**Julia Campos Torres Lage:** E aí, eh, se você conseguir levantar amanhã,  
**Rodrigo Silva De Carvalho:** Eu eu não  
**Julia Campos Torres Lage:** eu acredito que você não vai trabalhar, né? Você vai descansar, por favor. Eh, mas se você conseguir levantar até segunda-feira, aí eu fico com a parte só de montar o visual,  
**Rodrigo Silva De Carvalho:** queria.  
**Julia Campos Torres Lage:** com os dados que a gente trouxe até aqui e o que a gente discutiu, juntar isso com o fluxo que a gente já definiu também. Eu posso trazer algumas possibilidades de automação que eu conheço do do Git, né, de integração ali para eles mesmo, porque a ideia de fato eles trazerem uma solução pro que a gente tá tendo de problemática, uma vez que eles conhecem 100% ali do do que foi configurado,  
   
 

### 00:13:55

   
**Rodrigo Silva De Carvalho:** É isso.  
**Julia Campos Torres Lage:** as limitações, enfim.  
**Rodrigo Silva De Carvalho:** O que você precisa da minha parte é o número de repositórios oficial de SCD e  
**Julia Campos Torres Lage:** Eh,  
**Rodrigo Silva De Carvalho:** não não o que tá deprecated e assim por diante.  
**Julia Campos Torres Lage:** isso o número oficial do que tá ativo. E desses desse oficial, eh, se você for puxar, por exemplo, pela média de seis meses, eu preciso saber se na verdade vai ser considerado na estrutura toda, todos que estão ativos oficiais. E o que que é configurado de eh de fluxo de aprovação? Já pra gente é saber assim, é igual eu cheguei nesses que tem COD Ana e o que não tem, mas eu não tenho visibilidade se se ele tem e se é ativo. Uma, por exemplo, é um envio automático, se não é. Eu não sei se eu não consegui ver isso no relatório por causa do meu acesso.  
**Rodrigo Silva De Carvalho:** Tá bom, pode  
**Julia Campos Torres Lage:** Aí se você conseguir levantar isso tudo,  
**Rodrigo Silva De Carvalho:** deixar.  
**Julia Campos Torres Lage:** eu já levo uma visão mais assim. Hoje é assim, mas do que que isso aqui a gente pode atacar para fazer o fluxo ser da forma que a gente tá precisando,  
**Rodrigo Silva De Carvalho:** Uhum.  
   
 

### 00:14:55

   
**Julia Campos Torres Lage:** sabe? Pelo menos como uma versão inicial.  
**Rodrigo Silva De Carvalho:** Tá bom.  
**Julia Campos Torres Lage:** Fechou?  
**Rodrigo Silva De Carvalho:** Acho que até o meio-dia de segunda-feira eu consigo compartilhar com você.  
**Julia Campos Torres Lage:** Tá beleza. Eu achei melhor manter o papo aqui para poder explicar o porquê desses números, porque senão eu ia te mandar pro chat e às vezes ia ficar um pouco confuso.  
**Rodrigo Silva De Carvalho:** Não, tá bom, sem  
**Julia Campos Torres Lage:** E aí tendo isso,  
**Rodrigo Silva De Carvalho:** problema.  
**Julia Campos Torres Lage:** eu puxo eh, né, vou tentar puxar para quinta-feira ali, no máximo até quinta-feira eu papo com eles. Eh, aí um uma dúvida assim, você vai ter uma visão melhor. Quem que eu chamo de fondation? É o Rafa Léo. Tem alguém mais os  
**Rodrigo Silva De Carvalho:** É, o Zanon foi convidado para todas as conversas.  
**Julia Campos Torres Lage:** anons?  
**Rodrigo Silva De Carvalho:** O ideal é que o, tanto ele quanto o Aurélio participassem pelo menos dessas discussões iniciais para dar alguns direcionamentos ali, tanto o time de Foundation e os dois distinguish.  
**Julia Campos Torres Lage:** Tá,  
**Rodrigo Silva De Carvalho:** A minha sugestão seriam esses três, de fato,  
**Julia Campos Torres Lage:** tá.  
   
 

### 00:15:57

   
**Rodrigo Silva De Carvalho:** pra gente sair do outro lado mais rápido possível. Aí eu não sei o quanto você vai conseguir capitanear os três,  
**Julia Campos Torres Lage:** Certo.  
**Rodrigo Silva De Carvalho:** mas  
**Julia Campos Torres Lage:** É, vou tentar com as minhas habilidades.  
**Rodrigo Silva De Carvalho:** aí tem que pedir ajuda paraa sua big boss. pede  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** ajuda.  
**Julia Campos Torres Lage:** o Mateus acho que consegue dar um dar um apertinho nem vai dar certo, mas é porque a agenda deles é disputadíssima mesmo.  
**Rodrigo Silva De Carvalho:** Provavelmente  
**Julia Campos Torres Lage:** Meu Deus do céu. Eh, mas beleza. É, eu acho que eu assim, eu mando o convite e aí eu disparo uma mensagem também. Eu crio um canal, um canal não,  
**Rodrigo Silva De Carvalho:** eles estão naquele canal lá,  
**Julia Campos Torres Lage:** num grupo de mensagem.  
**Rodrigo Silva De Carvalho:** tá? Zanon,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** Aurélio,  
**Julia Campos Torres Lage:** do esse que você mandou mensagem hoje,  
**Rodrigo Silva De Carvalho:** tá todo mundo lá.  
**Julia Campos Torres Lage:** né?  
**Rodrigo Silva De Carvalho:** Tá todo mundo lá.  
**Julia Campos Torres Lage:** Ah, perfeito. Eu mando lá falando que a gente definiu, né? Temos os dados e aí precisamos discutir como eh precisamos apresentar um novo fluxo e discutir o que fazer para implementar.  
   
 

### 00:16:52

   
**Julia Campos Torres Lage:** Beleza,  
**Rodrigo Silva De Carvalho:** Exato.  
**Julia Campos Torres Lage:** fechou? Acho que é  
**Ariel Kauan:** Ô Rodrigo,  
**Rodrigo Silva De Carvalho:** Beleza.  
**Julia Campos Torres Lage:** isso.  
**Ariel Kauan:** só só aproveitando aqui a sala, eh, qual que era o prazo mesmo?  
**Rodrigo Silva De Carvalho:** Junho.  
**Ariel Kauan:** Só para mim deixar fixado final de junho,  
**Julia Campos Torres Lage:** 30 de junho.  
**Ariel Kauan:** tá? Então,  
**Julia Campos Torres Lage:** Ah, ô Rodrigo,  
**Ariel Kauan:** beleza.  
**Julia Campos Torres Lage:** deixa eu aproveitar o papo aqui também e tirar uma dúvida. Aqui a gente tá falando só de uma perninha que a gente prometeu ali nas partes de melhorias e tudo mais, mas eu vi algumas coisas de acesso, eh, por exemplo, de restrição de acesso, enfim. Você sabe me dizer como tá isso? assim, se tem gente tocando e se realmente a gente já fez, por exemplo, uma revisão do acesso, quem pode, quem não pode. Pode  
**Rodrigo Silva De Carvalho:** Algumas coisas já tem já tinha, né? Tipo assim, versionamento de ambiente de fato.  
**Julia Campos Torres Lage:** vir.  
**Rodrigo Silva De Carvalho:** Eh, primeiro que a gente não tem ambiente de desenvolvimento, né? A gente só tem stage e PRD.  
   
 

### 00:17:46

   
**Rodrigo Silva De Carvalho:** PRD não é necessariamente o dev que tem acesso, mas é uma conta que faz a locação do artefato novo no ambiente produtivo,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** né? É isso que eu tô querendo dizer.  
**Julia Campos Torres Lage:** tá.  
**Rodrigo Silva De Carvalho:** O cara só aprova o PR. Quem coloca o artefato em PRD não é o usuário dele, é um usuário desse serviço. Então,  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** essas coisas meio que já estão eh cobertas.  
**Julia Campos Torres Lage:** tá.  
**Rodrigo Silva De Carvalho:** Mas de qualquer maneira, o time de auditoria interna pegou todos aqueles itens, planilhou, posso até compartilhar com você, planilhou.  
**Julia Campos Torres Lage:** Ah, seria  
**Rodrigo Silva De Carvalho:** E aí agora a gente vai pegar um 3040 que precisa ser entregue na próxima semana,  
**Julia Campos Torres Lage:** legal.  
**Rodrigo Silva De Carvalho:** a primeira semana de maio, e vai olhar para cada step e ir coletando evidências para o quê? A gente já pacificou, já tá documentado, se o Bassin pedir e aí os que ficarem abertos a gente vai trabalhar com a nossa data limite, que é o final de junho.  
**Julia Campos Torres Lage:** Tá  
**Rodrigo Silva De Carvalho:** Aí esse da Gemud, essas coisas é o que estão ali no deadline.  
   
 

### 00:18:34

   
**Julia Campos Torres Lage:** b  
**Rodrigo Silva De Carvalho:** Então posso compartilhar com você aí. Quem tá tocando isso do meu time aqui é o Ivan, que é um el. Então eles já vão fazer essa primeira rodada coletando essas evidências. Acho que dali já dá para ter uma leitura do que tá pendente  
**Julia Campos Torres Lage:** maravilha. se você puder compartilhar,  
**Rodrigo Silva De Carvalho:** ainda.  
**Julia Campos Torres Lage:** porque aí eu consigo visualizar assim como que tá o todo, porque eu me eu, né, eu tô tocando só a parte do Gemmude, mas eu li o relatório e eu sei que são muitas mais  
**Rodrigo Silva De Carvalho:** Tem. Deixa eu já pegar aqui,  
**Julia Campos Torres Lage:** coisas.  
**Rodrigo Silva De Carvalho:** senão não cai a minha pilha. Pera aí. O William, William, o William andou. esse documento aqui.  
**Julia Campos Torres Lage:** Что?  
**Rodrigo Silva De Carvalho:** Vou dar um share aí com você. Só confirmar se chegou.  
**Julia Campos Torres Lage:** Ainda tomar um pouquinho. Ah, ah, às vezes se você não for dono da planilha, vai solicitar para quem é, né?  
**Rodrigo Silva De Carvalho:** Não, acho que não. Mas eu vou te mandar o link dele, ver se vai  
**Julia Campos Torres Lage:** Ah,  
**Rodrigo Silva De Carvalho:** direto.  
**Julia Campos Torres Lage:** fechou. Tem acesso aqui. Maravilha. Beleza. Depois eu vejo com mais calma. É só para eu entender o fluxo total, porque eu tô olhando só uma parte,  
**Rodrigo Silva De Carvalho:** M.  
**Julia Campos Torres Lage:** né? Aí ontem tava pensando nisso, eu falei: "Nossa, ninguém tiver olhando nada, tem que começar tudo zero". Mas eu imaginei que já tava em andament. Fechou? E aí qualquer qualquer dúvida,  
**Rodrigo Silva De Carvalho:** Beleza.  
**Julia Campos Torres Lage:** qualquer coisa, você pode me mandar como você vai est amanhã. Se você for mexendo nessão, você pode mandar que se eu tiver ali pelo telefone mesmo, te respondo qualquer coisa.  
**Rodrigo Silva De Carvalho:** Tá bom. combinado.  
**Julia Campos Torres Lage:** Fechou? É isso.  
**Rodrigo Silva De Carvalho:** Beleza,  
**Julia Campos Torres Lage:** Então, valeu. Valeu,  
**Rodrigo Silva De Carvalho:** valeu.  
**Julia Campos Torres Lage:** pessoal.  
**Rodrigo Silva De Carvalho:** Até mais. Falou.  
**Julia Campos Torres Lage:** Ciao. Ciao.  
   
 

### A transcrição foi encerrada após 00:20:57

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
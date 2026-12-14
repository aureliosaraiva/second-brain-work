# ð Observações  

 26 de mar. de 2026

## \[Contracts\] Daily

Convidados [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Daily](https://www.google.com/calendar/event?eid=bWU0cnF1ajBxNnBwbWYwdjdya2QxaDc5bTBfMjAyNjAzMjZUMTQzMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20) 

Registros da reunião [Transcrição](?tab=t.7rxffi65ni6x) 

  

### Resumo

O alinhamento inicial focou na criação de épicos e estimativas de desenvolvimento para Web Hook e processos de assinatura, com revisão de código e discussão de priorização de tarefas no roadmap.  
  
**Criação de Épicos e Estimativas**  
Três épicos relacionados ao Frame foram criados após o refinamento, com o Web Hook estimado em 1 semana e o processo completo de assinatura em 3 semanas. Foi notado que tarefas poderiam ser paralelizadas para acelerar o processo total de 4 semanas.  
  
**Priorização e Roadmap do Orquestrador**  
Para o roadmap, foi considerado implementar o endpoint de cancelamento antes devido ao menor tempo de esforço, dedicando o esforço de 1 mês da equipe para outras prioridades da nova arquitetura. A implementação do Orquestrador seria concluída até o dia 6, sendo um bloqueador principal para V1 e o milestone de alta.  
  
**Tratamento de Documentos Retidos**  
Foi identificado um problema de aproximadamente 30 documentos retidos no processo de assinatura, que seriam reexecutados via DLQ. O time decidiu que criará um Watch Dog para monitoramento e reexecução automática, priorizando sua criação sobre a delegação ao time de Ratari.

### Detalhes

  - **Alinhamento Inicial da Agenda**: Natan Rodrigues De Oliveira questionou a agenda da reunião, sugerindo que fosse mais interna, pois a equipe ainda estava em processo de construção de conhecimento, temendo que a inclusão de outras pessoas pudesse ser intimidante. Renato Filippelli esclareceu que a reunião não seria nada muito formal e que alguns membros estavam usando a agenda de formas diferentes ou nem a estavam utilizando ([00:00:00](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.720vsdn4hfix)). Como Natan Rodrigues De Oliveira queria ser transparente sobre a situação atual da equipe, eles decidiram deixar a expansão da agenda para um momento futuro ([00:01:52](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.s2b55j6q28au)).
  - **Revisão de Validação e Criação de Épicos**: Maicon Barbosa Fiuza estava mapeando a criação do \*step\* de \`create\` da V2 e estava testando a configuração do \`cap\` em \*stage\* para garantir que nada estava sendo quebrado. Renata Dias Batista compartilhou que, após o refinamento, foram criados três épicos relacionados ao \*Frame\*, abrangendo \*web hook\*, o processo de assinatura completo de \*back end\* e um \*spike\* de \*front end\* ([00:03:17](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.d6ok3lkki1e)).
  - **Estimativas de Desenvolvimento do Web Hook e Processos de Assinatura**: A estimativa de desenvolvimento para o \*Web Hook\* foi definida como uma semana, envolvendo diversas tarefas, enquanto o processo inteiro de assinatura foi estimado em um total de três semanas de desenvolvimento. Renata Dias Batista notou que, somando ambos, o total era de quatro semanas, mas a equipe conseguiria realizar tarefas em paralelo para acelerar o processo. O \*spike\* de \*front end\* foi estimado para ser concluído em um dia, e o objetivo seria conversar com uma pessoa-chave para entender o processo e definir as próximas estimativas ([00:04:48](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.cr7jqf2bjlwb)).
  - **Revisão de Código (Code Review)**: Maicon Barbosa Fiuza estava ajustando os campos da tarefa para utilizar apenas \`lap\` e \`version\`, ajustando o fluxo e se preparava para abrir a solicitação de \*merge\* no canal. Natan Rodrigues De Oliveira informou que já havia subido a \*Tesk\* filha, aberto o \*PR\*, e faria um teste em \*stage\* antes de colocá-la em \*code review\* ([00:05:59](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.akb4s8g5ey6l)). Maicon Barbosa Fiuza também estava ajustando a parte de \`signatura\` e \`documenti\` em outra tarefa para lidar com os novos eventos ([00:07:02](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.vp68yawlpasu)).
  - **Alinhamento sobre Implementação do Orquestrador e Roadmap**: Guilherme Malinski buscou confirmação de que seria criado um novo \*spike\* para implementar os \*steps\* no \*microfrontend\* do orquestrador. Guilherme Malinski também informou que havia trocado o épico de uma história de \*front end\* criada por Renata Dias Batista, referente ao ID V3, para contabilizar o esforço no épico correto de implementação do \*front end\* ([00:07:02](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.vp68yawlpasu)). Pensando no \*roadmap\*, Guilherme Malinski considerou que, dado o grande esforço da atual tarefa de um mês, eles poderiam tentar implementar o \*endpoint\* de cancelamento antes, pois o tempo seria menor, dedicando o esforço de um mês do time para outras prioridades da nova arquitetura ([00:08:05](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.kiwo171pgyax)).
  - **Tratamento de Chamados de Assinatura e Monitoramento de Documentos**: Natan Rodrigues De Oliveira relatou que o pessoal de consignado havia aberto um \*BOP\* sobre assinatura e, após uma análise mais profunda, identificou cerca de 30 documentos retidos, que deveriam ser reexecutados via DLQ ([00:08:05](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.kiwo171pgyax)). Eles planejam criar alertas e uma demanda para construir um \*Watch Dog\* para monitoramento ativo e reexecução automática, eliminando a necessidade de abrir chamados para documentos parados ([00:09:02](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.26f530kdrdyw)). Henrique Luiz Sousa solicitou que a criação do \*Watch Dog\* fosse priorizada pela equipe atual em vez do time de \*Ratari\*, pois este último ainda não tinha as permissões necessárias e o desenvolvimento era urgente ([00:09:56](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.thwal9uf8rh8)).
  - **Treinamento e Passagem de Conhecimento**: Henrique Luiz Sousa solicitou que Natan Rodrigues De Oliveira envolvesse Samuel e Gabriel para ensinar como realizar o reprocessamento, tratar e diagnosticar esses casos de documentos retidos, visando a centralização dessas análises neles quando obtiverem o acesso necessário. Henrique Luiz Sousa também mencionou que havia vários chamados em \*Components\* relacionados a contratos sem envio de e-mail, que poderiam ou não ter relação com os documentos que Natan Rodrigues De Oliveira estava tratando ([00:09:56](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.thwal9uf8rh8)).
  - **Status e Prazo de Conclusão do Orquestrador**: Renato Filippelli perguntou sobre a estimativa de tempo para as alterações do orquestrador. Maicon Barbosa Fiuza estimou que a criação seria finalizada na segunda-feira, com a conclusão geral até o dia 6 ([00:10:58](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.uv4ui6e3g6xz)). Guilherme Malinski confirmou que a implementação do orquestrador seria finalizada até o primeiro \*milestone\* e que o único esforço ainda pendente de mapeamento era o de associar o \*microfrontend\* aos \*steps\*. O time estava totalmente priorizado com esta tarefa do orquestrador, que era um bloqueador para a V1 e o \*milestone\* de alta ([00:12:08](https://docs.google.com/document/d/1EsZ0Q8PEy5w9TcxzNAyZMHmDC8g0WGRRNXzh-G72JZw/edit?ouid=108913238464406425154#heading=h.j097fgvqk84p)).

### Próximas etapas sugeridas

  - \[Maicon Barbosa Fiuza\] Criar Acéo: Criar acéo em produção e subir alteração do step de create V2 após validação em stage.
  - \[Natan Rodrigues De Oliveira\] Testar PR: Realizar teste em stage na Task filha e mover o Pull Request para code review.
  - \[Guilherme Malinski\] Escrever História: Escrever e detalhar a história para implementação do endpoint de cancelamento.
  - \[Natan Rodrigues De Oliveira\] Tratar Documentos: Reexecutar a DLQ para documentos retidos relacionados ao BOP. Criar alerta para ser notificado sobre documentos parados.
  - \[Natan Rodrigues De Oliveira\] Criar Card: Criar card de demanda para construir um Watch Dog de acompanhamento de documentos.
  - \[O grupo\] Implementar Watchdog: Puxar demanda da construção do Watch Dog internamente, não transferir para o time de Ratari.
  - \[Natan Rodrigues De Oliveira\] Treinar Equipe: Chamar Samuel e Gabriel para demonstrar reprocessamento e diagnóstico de documentos retidos.
  - \[Renato Filippelli\] Conversar Ronaldo: Conversar com Ronaldo sobre alternativas para o prazo de 6 de abril de liberação em produção do fluxo validado.

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=9ux3aGFXRN6cbjJwbChZDxISOAIIigIgABgFCA&detailid=standard)

# ð Transcrição  

 26 de mar. de 2026

## \[Contracts\] Daily - Transcrição

### 00:00:00

   
**Maicon Barbosa Fiuza:** E aí, gente, bom dia. Alô.  
**Renato Filippelli:** Bom dia,  
**Natan Rodrigues De Oliveira:** Alô. E aí,  
**Maicon Barbosa Fiuza:** E,  
**Natan Rodrigues De Oliveira:** pessoal?  
**Renato Filippelli:** Ja.  
**Natan Rodrigues De Oliveira:** Ô, ô, Rê, eu eu vi tua mensagem que tu mandou ali. Eh, ô, então, cara, é que eu tava pensando que essa agenda podia ser um pouco mais pra gente, porque a gente ainda tá meio que construindo conhecimento aqui, sabe? Aí eu não sei se talvez colocar outras  
**Renato Filippelli:** Ah. Acho que não é nada nada muito formal não,  
**Natan Rodrigues De Oliveira:** pessoas.  
**Renato Filippelli:** mano.  
**Natan Rodrigues De Oliveira:** Não, de boa,  
**Renato Filippelli:** Sei que acho.  
**Natan Rodrigues De Oliveira:** então.  
**Renato Filippelli:** Eu sei que veja o que você acha. É mais para cada um tá usando de uma forma,  
**Natan Rodrigues De Oliveira:** Uhum.  
**Renato Filippelli:** tá ligado?  
**Natan Rodrigues De Oliveira:** É, então é isso que eu não  
**Renato Filippelli:** E tem gente que não tá nem usando. Então eu vejo, cara,  
**Natan Rodrigues De Oliveira:** também  
**Renato Filippelli:** bastante oportunidade.  
   
 

### 00:01:52

   
**Renato Filippelli:** Eu não tô conseguindo tempo para juntar com o Marcelinho, pra gente fazer alguma coisa da da tribo, tá ligado? Mas se você se você vê que dá liga,  
**Natan Rodrigues De Oliveira:** entendi.  
**Renato Filippelli:** eu coloco uma galera aí. Que que você  
**Natan Rodrigues De Oliveira:** Não,  
**Renato Filippelli:** acha?  
**Natan Rodrigues De Oliveira:** então o que eu o que eu tava pensando é que talvez a gente ainda também tá nesse processo de construir aqui dentro. Aí eu não sei se a gente ficaria um pouco intimidado, sabe?  
**Renato Filippelli:** Ah, beleza.  
**Natan Rodrigues De Oliveira:** Porque eu queria meio que falar real assim.  
**Renato Filippelli:** Deixa paraa próxima.  
**Natan Rodrigues De Oliveira:** Ah,  
**Renato Filippelli:** Tem crisa não.  
**Natan Rodrigues De Oliveira:** não. Beleza, fechou.  
**Guilherme Malinski:** E aí, galera? Bom dia,  
**Natan Rodrigues De Oliveira:** Bom dia,  
**Renata Dias Batista:** Bom dia,  
**Guilherme Malinski:** M.  
**Maicon Barbosa Fiuza:** Bom dia,  
**Renata Dias Batista:** pessoal.  
**Natan Rodrigues De Oliveira:** Ja. Ô, bora começar.  
**Guilherme Malinski:** Bora, bora.  
**Renata Dias Batista:** Deixa eu compartilhar aqui  
**Natan Rodrigues De Oliveira:** Beleza.  
   
 

### 00:03:17

   
**Renata Dias Batista:** então. Ã, de don, tem alguma coisa que alguém queira comentar aqui?  
**Natan Rodrigues De Oliveira:** Não.  
**Maicon Barbosa Fiuza:** Não.  
**Renata Dias Batista:** Bom,  
**Natan Rodrigues De Oliveira:** M.  
**Renata Dias Batista:** validation. Eh, tem essa aqui do Michael de mapear a criação do step de create de  
**Maicon Barbosa Fiuza:** Boa.  
**Renata Dias Batista:** V2.  
**Maicon Barbosa Fiuza:** Isso. Subir esse cara agora. Acho quase agora. Acho que é uns 10 minutos. Aí eu tô testando em stage ali para tô acompanhando ali para ver se configuração do cap ali não tá quebrando nada. Aí validando, eu vou também criar o acéo ali em prodis subir esse cara.  
**Renata Dias Batista:** Beleza? Eh, comigo aqui validation, eh, tem essa do Frame. Ontem a gente fez o refinamento, eh, e aí então eu criei aqui três épicos. Eh, então aqui uma do a gente separou, né, dividiu entre eh web hook que tem lá eh o próprio eh processo inteiro ali de assinatura, então que é um processo novo, então back end aqui e a gente colocou a parte do front end, que aqui na verdade é só um spike pra gente poder ver ali o que que realmente vai precisar fazer.  
   
 

### 00:04:48

   
**Renata Dias Batista:** Eh, e aí conversando ontem de estimativa, a gente colocou aqui eh pro Web Hook uma semana de desenvolvimento. Eh, essa aqui a gente tem bastante coisa aqui dentro, são várias tarefinhas aqui. E aí, eh, juntando todos aqui, a gente colocou um total de três semanas de desenvolvimento. E aí tem bastante coisa que a gente consegue fazer junto paralelo e, e dar uma adiantadinha nesse tempo. Mas então, juntando, opa, não era para fechar não. Então, juntando as duas aqui. deu um total aqui de, né, quatro semanas. Esse do spy que a gente vai fazer, provavelmente vai ser um dia só. A gente vai conversar ali com o, esqueci o nome dele, mas tem um é uma pessoa ali pra gente procurar, pra gente poder conversar e e fazer. Então assim, vai ser uma reunião praticamente ali pra gente poder entender o o processo aqui do frontend e poder fazer as próximas estimativas. Então, eh, essas duas aqui ficaram com um mês e essa aqui, né, em um dia, pra gente poder definir o resto aqui. Lembrando que a gente vai conseguir fazer coisas aqui em paralelo. E aí, só mesmo para validar aqui, para poder repassar para para todo mundo.  
   
 

### 00:05:59

   
**Renata Dias Batista:** E aí eu já fecho isso aqui. Aí a gente pode eh começar essa aqui quando quando tiver liberado lá as outras tarefas. Em corte review. Tem uma aqui com eh o Maichael  
**Maicon Barbosa Fiuza:** Boa. Essa daí só tá ajustando ali os campos que agora estão como no label,  
**Renata Dias Batista:** também.  
**Maicon Barbosa Fiuza:** né, que a gente agora só vai pegar ali lap e a version. Aí eu dei uma ajustada ali também no fluxo. Aí eu vou mandar ali no canal já. Esse cara abrir agora de manhã. Ah.  
**Renata Dias Batista:** Beleza. Duim. Tem duas aqui com o Natã. Quer falar das duas últimas  
**Natan Rodrigues De Oliveira:** Sim. Eh, uma história a Tesque filha,  
**Renata Dias Batista:** vezes?  
**Natan Rodrigues De Oliveira:** né? Eh, esse cara eu já coloquei, quer dizer, eu já subi ele, abri o PR, mas ainda vou fazer um teste em stage, depois eu mando para vocês, tá? Aí eu coloco em code review.  
**Renata Dias Batista:** Beleza.  
   
 

### 00:07:02

   
**Renata Dias Batista:** Eh, do Michael.  
**Maicon Barbosa Fiuza:** Boa. Essa primeira é a história e a última ali é a última tarefa dessa história. Aí eu só tô ajustando nela a parte do signatura e documenti, pra gente lidar com esses eventos agora.  
**Renata Dias Batista:** Beleza? Eh, as minhas, né, que a gente criou ali junto, então tão aqui audiu já para explicadas e e já passadas por elas. E aí, então é isso de bord.  
**Guilherme Malinski:** Aí acho que só para ver se eu tô alinhado aqui também dessa da implementação do orquestrador, a gente ainda vai criar mais uma spike para poder fazer lá o a implementação dos steps pro microfrontend, né? Beleza? Tá aí eu só mudei ali também, tá? A história que você criou,  
**Renata Dias Batista:** Isso.  
**Guilherme Malinski:** Renata, da do frontend do ID V3 nas telas. Eu troquei o épico ali para que a gente contabilize o esforço e o ganho no outro épico que é de fato para implementar o front end, tá? Aí se der um F5 aí, acho que já atualizou, mas só para só para avisar porque deve tá apitando o seu e-mail aí que eu mexi já.  
   
 

### 00:08:05

   
**Renata Dias Batista:** Mhm.  
**Guilherme Malinski:** Ó, já tá em outro épico já.  
**Renata Dias Batista:** É, trocou aqui já. Beleza.  
**Guilherme Malinski:** Tá bom. Beleza, combinado. E aí acho que antes dessa,  
**Renata Dias Batista:** Угуm.  
**Guilherme Malinski:** essa, mas aí é pensando só no roadmap, tá? Mas eu acho que antes dessa, dado o esforço aí que vai ser um pouco grande, talvez a gente tente implementar o end point de cancelamento de uma vez já, tá? Porque daí eu acho que vai ser menos tempo do que essa daí de um mês, que daí essa de um mês a gente dedica ao esforço do time todo ali, dependendo do que for vindo lá da da nova arquitetura, tá? Aí eu vou só escrever a história depois e detalhar aqui pra gente, mas só para alinhar vocês aí. Fechou?  
**Renata Dias Batista:** Beleza.  
**Guilherme Malinski:** Mais algum ponto aí?  
**Renata Dias Batista:** De board. Acho que não. Ah.  
**Natan Rodrigues De Oliveira:** Eu tenho, eu tenho um ponto aqui, pessoal. Eh, ontem, ontem o pessoal de consignado abriu um BOP, eh, para falar de assinatura.  
   
 

### 00:09:02

   
**Natan Rodrigues De Oliveira:** Eh, eu dei uma olhada, eu não não vi nenhum problema aqui do nosso lado, aparentemente tava tudo certinho, né? Mas ol, hoje inclusive eles voltaram falando que tem alguns clientes que estão reclamando. E aí, olhando um pouco mais a fundo, eu vi que tem uns 30 documentos ali que eh ficaram retidos, tá? Eu vou reecutar a DLQ e tudo mais, vou criar alerta também pra gente ser alertado com com isso. Mas eu acho que é importante a gente também criar uma demanda ali para construir um watch Dog, pra gente ter um acompanhamento um pouco mais ativo, né? Então se a gente vê que tem documentos parados,  
**Guilherme Malinski:** M.  
**Natan Rodrigues De Oliveira:** a gente já consegue reexecutar sem precisar ficar abrindo chamado e tudo mais. Só que eu queria entender se esse watchog eu já posso colocar pro time de ratari.  
**Henrique Luiz Sousa:** Pode sim.  
**Natan Rodrigues De Oliveira:** Fechou?  
**Henrique Luiz Sousa:** Eh, você colocar você disse para tocar para eles, né?  
**Natan Rodrigues De Oliveira:** Isso.  
**Henrique Luiz Sousa:** Sim,  
**Natan Rodrigues De Oliveira:** Eu vou criar o card aqui,  
**Henrique Luiz Sousa:** sim.  
**Natan Rodrigues De Oliveira:** aí eu boto lá no no board deles,  
   
 

### 00:09:56

   
**Henrique Luiz Sousa:** Tá bom. É,  
**Natan Rodrigues De Oliveira:** né?  
**Henrique Luiz Sousa:** ô ã, acho que é melhor a gente puxar aqui, cara.  
**Natan Rodrigues De Oliveira:** Aqui,  
**Henrique Luiz Sousa:** É muito,  
**Natan Rodrigues De Oliveira:** tá?  
**Henrique Luiz Sousa:** você acha que é muito complexo fazer a execução ou não dá  
**Natan Rodrigues De Oliveira:** Hum. Não,  
**Henrique Luiz Sousa:** para a criação ali, não, né? Então vamos puxar aqui porque eles ainda estão sem permissão de nada.  
**Natan Rodrigues De Oliveira:** não.  
**Henrique Luiz Sousa:** por eles fazerem lá.  
**Natan Rodrigues De Oliveira:** Ah, verdade.  
**Henrique Luiz Sousa:** E é uma coisa meio urgente, né, para pra gente ter esse alerta. E aí eu ia te pedir também para chamar eles, chamar o o Samuel e o Gabriel para mostrar como que faz esse reprocessamento, como que trata esse esse caso, né, como faz o diagnóstico. Acho que não vai dar tempo de fazer hoje por conta do, sei lá, né? A gente tem almoço agora, PI Planning à tarde, mas tem tenta envolver eles,  
**Natan Rodrigues De Oliveira:** M.  
**Henrique Luiz Sousa:** por favor, e fazer essa passagem de conhecimento para eles conseguirem tratar.  
**Guilherme Malinski:** Да.  
**Henrique Luiz Sousa:** Eh, lá em components, a gente tá com uns, sei lá, cinco, seis chamados relacionados a contrato que não foi enviado o e-mail.  
   
 

### 00:10:58

   
**Henrique Luiz Sousa:** Também pode ter relação até com os que vai tratar agora, mas eh pode podem ser outros casos também,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Henrique Luiz Sousa:** né?  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** Boa.  
**Natan Rodrigues De Oliveira:** Fechou.  
**Henrique Luiz Sousa:** O Samuel já solicitou acesso. Gabriel tá solicitando também. Aí, assim que eles estiverem com acesso com tudo certinho, a gente vai centralizando mais neles. Aí eles vão puxando os próximos, as próximas análises e vão pedindo ajuda caso necessário.  
**Natan Rodrigues De Oliveira:** Beleza.  
**Henrique Luiz Sousa:** Belê? Fechado. Então, galera. Fala Renato.  
**Renato Filippelli:** pessoal, eh, da parte ali de do orquestrador de de assumir os steps, a gente chegou a chegar numa estimativa. Não, não sei se a gente conseguiu eh bater o martelo ali, mais ou menos no tempo que a gente prevê as alterações.  
**Natan Rodrigues De Oliveira:** Maon quer responder?  
**Maicon Barbosa Fiuza:** Acho que tava até Uhum. A gente tá subindo agora já última parte. Acho que a Creit até segunda ali consegue subir as alterações, mas eu acho que a gente fechou ontem até dia 6.  
   
 

### 00:12:08

   
**Guilherme Malinski:** É o primeiro maestão a gente deve terminar. Ô Renato, tudo. A a única que tá pendente ainda de mapear talvez o esforço é a de associar o microfrontend aos steps também,  
**Maicon Barbosa Fiuza:** Ч.  
**Guilherme Malinski:** sabe? Então se se auto manda cont generation pending,  
**Henrique Luiz Sousa:** Yeah.  
**Guilherme Malinski:** qual que é a tela do microfront? Tá completed, qual que é a tela? Sabe? Vai faltar só esse esforço o restante, os meninos já estão bem agilizados  
**Renato Filippelli:** Boa.  
**Guilherme Malinski:** ali.  
**Renato Filippelli:** Eh, não. Beleza. que a o pessoal tá com previsão de liberar em produção o fluxo validado já no dia 6 de abril, né?  
**Guilherme Malinski:** Isso.  
**Renato Filippelli:** Aí talvez a gente precise de um tempo a mais. Eu não sei se tem alguma alternativa pra gente fazer referente a esse ponto, mas eu vou conversar com o Ronaldo ali para passar para  
**Guilherme Malinski:** Eu acredito que dá pra gente correr,  
**Renato Filippelli:** eles.  
**Guilherme Malinski:** tá, com essa daí do microfrontend aí. O esforço tá total nessas três, na nessa tarefa do orquestrador que vai ser o teoricamente ela é um blocker aí pro pra V1 lá, né, pro milon de alta, tá? Então o time tá todo priorizado com ela também. Fechou?  
   
 

### A transcrição foi encerrada após 00:13:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
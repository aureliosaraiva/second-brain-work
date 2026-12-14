# **ð Observações**  

 jun. 25, 2026

## **\[Trust\] Daily**

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MjVUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?usp=drive_web&tab=t.jm97j6jtonf6) 

  
  

### **Resumo**

Reunião de alinhamento técnico definiu a estrutura das abas do sistema via integração de documentos e tarefas.  
  
**Arquitetura e interface visual**  
Decidiu-se manter as decisões assistidas e a aba de documentos como componentes separados na interface para garantir clareza operacional. A consolidação dos anexos na aba de documentos simplificará a visão do analista.  
  
**Status de desenvolvimento técnico**  
Equipe reportou avanços na integração de endpoints e backend, enquanto desafios de filtragem de dados persistem. O foco atual segue na integração entre os documentos da LAP e as informações de Trust.  
  
**Definições de fluxos orquestrados**  
Priorizou-se a análise do novo fluxo do orquestrador para verificar a resolução automática de correlação entre documentos. A implementação de etiquetagem técnica aguardará a validação desta nova arquitetura.

  
  

### **Próximas etapas**

  - \[Erika Miwa Takahama\] Validar Abordagem Documentos: Validar a proposta da aba de documentos com as equipes de Formalização, Guia e Tati, além de consultar Rafa sobre alternativas.
  - \[Gustavo Akira Uekita\] Adicionar Metadados Trust: Implementar tags ou metadados no Trust para categorizar tipos de documentos, facilitando a filtragem por residência ou renda.
  - \[Luiz Morais\] Compartilhar Materiais Fluxo: Enviar os documentos e materiais explicativos do fluxo da decisão assistida para a equipe.
  - \[Gustavo Akira Uekita\] Executar Inersch Transunion: Realizar o inersch junto a Transunion para viabilizar a documentoscopia de documentos não estruturados.
  - \[Mateus Alcova\] Consultar IDs: Obter os identificadores de plataforma relacionados ao fluxo de Lap.
  - \[Luiz Morais\] Enviar informações: Encaminhar o conteúdo enviado pelo Marcelinho para o Mateus Alcova.
  - \[O grupo\] Analisar fluxo: Verificar a integração do novo fluxo com identificadores de documentos e plataformas.

  
  

### **Detalhes**

  - **Descoberta da aba de documentos**: Erika Miwa Takahama identifica a existência de uma aba de documentos já implementada no visualizador da busca de propostas (LAP) e sugere centralizar o gerenciamento de documentos nela, em vez de utilizar o modelo de cartões anterior para evitar confusão ([00:00:27](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.o7a7cgn79ik2)).
  - **Clarificação do escopo das atividades**: Luiz Morais esclarece que a área em desenvolvimento é o "Gerenciador de Atividades", destinado a decisões assistidas, e que existe uma distinção entre documentos que requerem aprovação e o histórico geral de documentos da proposta ([00:03:09](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.vnd979fyhpwk)).
  - **Simplificação da interface de anexos**: Erika Miwa Takahama propõe consolidar os componentes de anexos do analista (como laudos ou comprovações) na nova aba de documentos, tratando-os como documentos regulares para simplificar a interface e resolver o questionamento de Gustavo Bertolino sobre a redundância de colunas ([00:04:17](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.wwt7vwsixsxl)).
  - **Visualização de documentos em decisões assistidas**: Erika Miwa Takahama sugere manter a aba de documentos na área de decisões assistidas para permitir que analistas visualizem documentos históricos caso uma tarefa seja reaberta após o envio de novos documentos pelo cliente ([00:05:13](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.pkiqeipvz46a)).
  - **Organização entre histórico e pendências**: Luiz Morais e Erika Miwa Takahama discutem a necessidade de separar visualmente os documentos pendentes de aprovação daqueles que já compõem o histórico, mantendo a tela de decisões focada no que o analista precisa avaliar ([00:06:29](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.4lgong16rt17)).
  - **Manutenção da visão de histórico**: Erika Miwa Takahama define que a aba de documentos funcionará como um histórico completo, mantendo a necessidade da tela de tarefas para que o analista saiba exatamente onde tomar decisões, enquanto a aba de documentos serve como consulta centralizada ([00:07:36](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.kof7umr1wye7)).
  - **Complexidade do status dos documentos**: Gustavo Akira Uekita aponta a dificuldade de correlacionar o status de um documento com o status da tarefa, uma vez que o sistema de documentos não possui integração nativa com as decisões assistidas, tornando difícil identificar automaticamente se um documento foi verificado ou analisado ([00:11:11](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.nod1jsgrj81z)).
  - **Separação de conceitos entre decisões e documentos**: O grupo conclui que decisões assistidas e documentos devem permanecer como abas separadas na interface, visto que nem todas as decisões (como vistorias) envolvem documentos, sendo necessário que o sistema suporte ambos os cenários de forma distinta ([00:14:10](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.e6dy6fh9ar1s)).
  - **Fluxo de trabalho dos consultores**: Erika Miwa Takahama esclarece que o papel do consultor no processo é adicionar "anexos" (como capturas de tela ou comprovações) e não documentos formais do cliente, e o grupo concorda em manter a funcionalidade atual enquanto aguardam definições dos gerentes de produto ([00:16:24](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.9npqokdhb81x)).
  - **Status de desenvolvimento de Thiago Lobo Da Silva e Mateus Alcova**: Thiago Lobo Da Silva informa que submeteu a tarefa T5 para revisão de código e iniciou a T6, enquanto Mateus Alcova relata estar integrando o backoffice com o endpoint de "Trust" para requisitar os cartões de documentos conforme a LAP ([00:18:56](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.iic4pefzrr1c)).
  - **Atualizações de Gustavo Akira Uekita**: Gustavo Akira Uekita confirma a conclusão do backend para documentos de renda, a funcionalidade de documentos independentes e o início de uma nova frente com a TransUnion para documentos não estruturados, estando agora focado no desenvolvimento do frontend ([00:21:50](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.8y4zi5jjjlq)).
  - **Bloqueios e mudanças no fluxo de orquestração**: Luiz Morais reporta atrasos na criação da tarefa de decisão assistida devido a mudanças no fluxo orquestrador e a necessidade de aguardar novas definições e documentos disponibilizados por Marcelino para desbloquear o desenvolvimento ([00:23:24](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.7yjt2zp7gz68)).
  - **Desafios na integração de dados**: Mateus Alcova e Luiz Morais discutem a necessidade de garantir a correta integração entre os documentos da LAP e as informações de "Trust", questionando se o novo fluxo simplificará a consulta de IDs externos sem a necessidade de múltiplos filtros manuais ([00:24:49](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.v8fn3fni56vf)).
  - **Dificuldade de filtragem técnica**: Gustavo Akira Uekita alerta para a complexidade de filtrar documentos específicos (como residência versus renda) dentro de "Trust" apenas pelo ID externo, sugerindo a possibilidade de adicionar marcações (tags) ou metadados para facilitar a recuperação dos dados ([00:29:17](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.1r2h5f9ty0cg)) ([00:31:06](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.d95ztd5owmu3)).
  - **Decisão sobre o próximo passo técnico**: A equipe decide priorizar a análise do novo fluxo documentado por Marcelino antes de implementar a tarefa de etiquetagem de documentos, para verificar se a nova arquitetura já resolve a necessidade de correlação entre os documentos e a LAP ([00:34:01](https://docs.google.com/document/d/1W3EGGdym-46ALHhwpFxtWN5Lqo4g0oFenEggRrq8pKI/edit?ouid=108913238464406425154#heading=h.3lwi2djfwz93)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XjWoOjigTCm99jcle8-bDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 jun. 25, 2026

## **\[Trust\] Daily - Transcrição**

### **00:00:27**

  

**Gustavo Akira Uekita:** Bago.

**Thiago Lobo Da Silva:** Bom dia, mano. Beleza.

**Gustavo Akira Uekita:** Beleza.

**Erika Miwa Takahama:** Bom dia,

**Gustavo Akira Uekita:** Erik.

**Erika Miwa Takahama:** tudo bom,

**Thiago Lobo Da Silva:** No.

**Mateus Alcova:** Fala aí, pessoal. Bom dia.

**Erika Miwa Takahama:** Al Cova. Você não sabe queido, o que que o Keido descobriu?

**Gustavo Akira Uekita:** B

**Mateus Alcova:** O

**Erika Miwa Takahama:** Tem uma aba de documento já lá no visualizador de LP.

**Mateus Alcova:** quê?

**Erika Miwa Takahama:** Ele falou contigo já.

**Mateus Alcova:** Não tem uma aba de dos docs lá.

**Erika Miwa Takahama:** já tem a E aí quem implementou foi

**Mateus Alcova:** Eita.

**Erika Miwa Takahama:** Aurélio e eu acho que a ideia dele era centralizar tudos doc lá, né, para aparecer tudo. Aí eu sabe o que eu tô pensando? Tô pensando em simplificar. aquela parte de anexar documento, em vez de ser um card, ser uma aba de documentos, essa aba de documentos que a gente já tem no visualizador, só colocar um adicionar,

**Mateus Alcova:** Aham.

**Erika Miwa Takahama:** adicionar documento assim e aí faz aquele mesmo,

  
  

### **00:02:17**

  

**Mateus Alcova:** Lá dentro, né?

**Erika Miwa Takahama:** é mesmo comportamento lá do drawer lateral e tal, mas eh deixar uma aba mesmo, porque a gente vai ficar com essas informações em vários lugares de forma diferente, vai ficar mais confuso depois,

**Mateus Alcova:** Entendi. Putz. Nossa,

**Erika Miwa Takahama:** tá?

**Mateus Alcova:** eu nunca vi sábado. Deixa eu dar uma olhadinha lá

**Erika Miwa Takahama:** Também não sabia que tinha.

**Mateus Alcova:** depois.

**Erika Miwa Takahama:** Ainda bem que o Kid achou porque

**Mateus Alcova:** Caraca,

**Erika Miwa Takahama:** nossa,

**Mateus Alcova:** mas fica aí dentro de eh da da lap. A como que chama a tela da LAP?

**Erika Miwa Takahama:** Lap é a busca de proposta.

**Mateus Alcova:** Eh, esqueci agora. visualizador, né, de

**Erika Miwa Takahama:** Visualizador. Isso.

**Mateus Alcova:** propósito.

**Luiz Morais:** É, achei aqui mesmo. Pronto. Visualizador

**Erika Miwa Takahama:** Tô uma

**Luiz Morais:** deitos.

**Erika Miwa Takahama:** bagunça.

**Mateus Alcova:** Nossa, base de

**Luiz Morais:** Documentos agora que ele não tá

**Mateus Alcova:** proposta.

**Erika Miwa Takahama:** É, não tem nenhum aí não.

  
  

### **00:03:09**

  

**Luiz Morais:** implementado,

**Erika Miwa Takahama:** Tá implementido achou um print com uma tela com eh na

**Luiz Morais:** sabe?

**Erika Miwa Takahama:** verdade me mandou um print na tela com documentos já.

**Mateus Alcova:** Com os doc já retornados.

**Luiz Morais:** Mas me me tira uma dúvida. Érica. Você tá falando que o o a Cova tá criando um aba de documentos, mas é em outra área. Você tá falando que não será necessário porque irá usar essa. O que ele tá criando é nessa área aqui, ó. Ó, eu tô em busca de proposta que ele tá criando aqui, ó, gerenciador de atividades. E aí vem nessa área aqui, gerenciador de atividades. Tem um, aí vai ter nossa aba de documentos aqui para quando a pessoa que vai fazer a decisão assistida, ela consultar também aquele documento que ela vai aprovar ou reprovar. Aí, pelo que eu entendi,

**Erika Miwa Takahama:** É.

**Luiz Morais:** essa outra aqui já é para acompanhar algo geral. Pera aí que eu voltar de novo. É para acompanhar algo geral da proposta. Já tem tudo da proposta aqui. É outra área,

**Erika Miwa Takahama:** Eh, o, a ideia desse daí realmente é ser histórico,

  
  

### **00:04:17**

  

**Luiz Morais:** ó.

**Erika Miwa Takahama:** aquele outro tomar decisão sobre a tarefa. Só que falando especificamente sobre anexar, eh, é que acho que vocês não estavam na discussão, mas a gente tinha o componente de anexar,

**Mateus Alcova:** M.

**Erika Miwa Takahama:** adicionar anexos, eh, que era pro analista colocar, tipo, a comprovação de que ele fez a aquela análise ou colocar o laudo, que é o causo caso ca caso de vistoria, assim.

**Luiz Morais:** M.

**Erika Miwa Takahama:** E aí todo esses documentos também vai ficar salvo no documents. E aí isso tem uma, não sabe, a gente não teria como distinguir muito bem assim. tem, né?

**Luiz Morais:** o que fica lá,

**Erika Miwa Takahama:** que eu acho que você é que eu seria do lista

**Luiz Morais:** o que fica aqui, né? Então, como seria lá? Fica os documentos lá.

**Erika Miwa Takahama:** cliente.

**Luiz Morais:** Fica os documentos que precisa de aprovação, reprovação e aqui ficariam todos. É

**Erika Miwa Takahama:** Isso. Só que o esses anexos que o analista também colocaria também vai ficar aí.

**Luiz Morais:** isso?

**Erika Miwa Takahama:** Eh, e ele também vai ter que visualizar aí.

  
  

### **00:05:13**

  

**Erika Miwa Takahama:** Eh, e aí a gente tava fazendo um componente só para anexo, sendo que no final ele tá sendo um considerado como documento documento,

**Luiz Morais:** M.

**Erika Miwa Takahama:** né? E aí o questionamento até veio do Gustavo Bertolini de Bertolino, né? Eh, de eh vai ficar uma coluna ali de anexos e aí depois vai ficar do lado documento, né, do comprovante que tem que ser sinalizado e poderia ser confuso. Aí a gente entrou numa discussão se deveria ou não ser o componente de anexo ou se deveria ser da outra forma. E aí a gente descobriu agora essa aba de documentos assim.

**Mateus Alcova:** f\*\*\*.

**Erika Miwa Takahama:** Eh, e eu acho que para simplificar,

**Luiz Morais:** นะ

**Erika Miwa Takahama:** talvez faça mais sentido manter essa aba de documentos e só mandar ela para decisões assistidas, até porque tem um outro problema que eu vou até falar com Gu agora, que é o time eh, por exemplo, uma tarefa foi penciada e aí ela retornou depois, né, que o cliente anexou um novo um novo documento lá no autoserviço. Como que o analista vai ver que a tarefa antes foi penciada e os documentos da tarefa anterior, tipo histórico do que aconteceu no documento anterior, sabe?

  
  

### **00:06:29**

  

**Erika Miwa Takahama:** Eh, talvez faça sentido já colocar essa aba de documentos lá na decisões assistida mesmo e ele consegue ver.

**Luiz Morais:** É, parece que tá redundante mesmo, né? Então,

**Erika Miwa Takahama:** É,

**Luiz Morais:** talvez criar uma coisa só e tanto aparecer lá quanto aparecer aqui,

**Erika Miwa Takahama:** é exato,

**Luiz Morais:** né? Boa.

**Erika Miwa Takahama:** exato.

**Luiz Morais:** Mesmo componente.

**Erika Miwa Takahama:** Ah, eu só vou bater com de novo com formalização e com

**Luiz Morais:** Sì.

**Erika Miwa Takahama:** o guia aqui e a Tati, se ela conseguir. E aí acho que a gente vai nesse caminho. Eu espero que agora vá.

**Luiz Morais:** Ó, um, o que eu pensei aqui, como aqui não está implementado, lá já tem algumas coisas implementadas com relação à aquela questão de aprovar, reprovar, aí pode fazer sentido aqui em documentos a gente ter eh dentro da aba de documentos para organizar, aparecer os documentos que requer aprovação e aí nessa aba dos que requer aprovação, chamar para aparecer o documento que a Alcova tá, o componente que o Alcova tá criando lá, né? E aí o essa outra parte, os documentos já aprovados, não sei, encontrar alguma forma, tipo documentos pendentes, documentos já aprovados e os pendentes carregam o componente de

  
  

### **00:07:36**

  

**Erika Miwa Takahama:** Eu não, eu eu acho que eu não colocaria eh deixa eu

**Luiz Morais:** lá.

**Erika Miwa Takahama:** compartilhar a tela aqui. tava pensando para tela agora de documentos era isso, de ter só aqui o histórico de todos os documentos e e o botão de adicionar documento, né? Eh, só que aí eu acho que eu não tiraria essa tela aqui ainda. Ela vai existir, porque é aqui onde ele vai tomar decisão e ele vai saber o que que ele tem que tomar decisão em cima, tá? Eh, a gente avisa o que que ele tem que ver, aonde ele vai acessar e tal. Eh, até aqui no caso de vistoria, por exemplo, ele não vai acessar o document aqui, ele vai acessar o fornecedor. Então, tem um um pouco de diferença, né? E aí também eu acho que se fosse jentalizar tudo as ações aqui dentro dessa daqui, pode ficar um pouco confuso também, porque tem vai ter várias ações com visualizar e adicionar documento. Eh, vai ter todos os documentos aqui, então talvez isso também atrapalhe na análise, sabe? Então, eu acho que eu ainda manteria aqui, eh,

**Luiz Morais:** Да.

**Erika Miwa Takahama:** mas o anexo que tava aqui, a proposta, eu mataria e deixaria tudo com uma aba de documentos mesmo.

  
  

### **00:09:03**

  

**Erika Miwa Takahama:** E aqui fica meio que um histórico de documentos. É isso.

**Gustavo Akira Uekita:** Sento.

**Mateus Alcova:** Ah, legal. Virou uma aba, né,

**Erika Miwa Takahama:** Mas eh aí pelo menos a gente utiliza o

**Mateus Alcova:** pô? Bacana. A solução fica mais alinhado.

**Erika Miwa Takahama:** que foi feito já, né?

**Mateus Alcova:** Aham.

**Erika Miwa Takahama:** Mas eh é isso. Acho que dá para mudar ainda se vocês acharem que não faz sentido

**Luiz Morais:** É,

**Erika Miwa Takahama:** também.

**Luiz Morais:** fica só um uma lacuna aqui para mim. Essa aba aí, beleza, ela mostra todos os documentos eh com a visualização, parte mais histórica, a aba que vai aprovar, você poderia mostrar ela de novo, onde vai aprovar o documento, onde aparece o documento pendente, aí ela apareceria assim, boa. Jeito que tem vistoria aí, ó, aba vistoria seria alguma alguma aba para que para que apareça listas e documentos pendentes para aprovação. Aí depois que aprova ela vai pra aba de histórico aí. abre de documento.

**Erika Miwa Takahama:** Depois

**Luiz Morais:** Como seria mais ou menos as abas em que tem os pendentes e os que já são sua

  
  

### **00:10:01**

  

**Erika Miwa Takahama:** é,

**Luiz Morais:** história?

**Erika Miwa Takahama:** vai ficar mostrando lá no histórico mesmo. Mesmo tipo aqui vistoria não é um bom caso, né? Deixa eu pegar o de residência

**Luiz Morais:** Como separar esses que já estão aprovados, dos reprovados, por exemplo, ou eh reprovados dos que já tiveram a decisão.

**Erika Miwa Takahama:** aqui vai ficar como um histórico mesmo e para ele adicionar o parecer dele, né? as comprovações ou o laudo. Eh, aí aqui não vai ficar, mas documento vai ter que mudar talvez paraa tarefa.

**Luiz Morais:** tarefas boa.

**Erika Miwa Takahama:** Eh, é, deixa eu só tirar isso aqui.

**Luiz Morais:** Boa.

**Erika Miwa Takahama:** É que tira eh,

**Luiz Morais:** Independente da label aí da aba,

**Erika Miwa Takahama:** tá.

**Luiz Morais:** vão ser duas, né?

**Erika Miwa Takahama:** É o que que eu tô pensando,

**Mateus Alcova:** Sì.

**Erika Miwa Takahama:** tá? E aí eu pensei isso 10 minutos atrás.

**Luiz Morais:** О.

**Erika Miwa Takahama:** eh vai ter essa de tarefa, onde ele vai saber onde ele tá, eh, o que que ele tem que fazer e tomar decisão. Então, ele vai vir aqui, pode abrir também o comprovante de residência e já eh fazer a ação aqui.

  
  

### **00:11:11**

  

**Erika Miwa Takahama:** Eh, e aqui o de documentos vai ser todo histórico. E aí tem um ponto que você comentou,

**Gustavo Akira Uekita:** M.

**Erika Miwa Takahama:** realmente o que já foi colocado aqui nesse complemento de residência também vai aparecer

**Luiz Morais:** Perfeito.

**Erika Miwa Takahama:** aqui. Isso aí acho que não tem como a gente evitar, né?

**Luiz Morais:** Pode ser com status ou situação status, né,

**Erika Miwa Takahama:** É,

**Luiz Morais:** para poder e por que tudo e por que não tudo numa aba só?

**Erika Miwa Takahama:** daria para ter um status, né? Mesmo é que eu acho que vai ficar

**Luiz Morais:** Aí a você teria, por exemplo, ações, status e ações.

**Erika Miwa Takahama:** muito.

**Luiz Morais:** Aí separaria pela coluna status e ações.

**Gustavo Akira Uekita:** เ

**Luiz Morais:** Estatus aprovado, reprovado, pendente ações. Eh, aprovado, reprovado, só visualizar.

**Erika Miwa Takahama:** Eu tinha feito uma proposta meio assim, tá? antes, mas eu eu tinha feito um com um com essa daqui,

**Luiz Morais:** pendente.

**Erika Miwa Takahama:** essa visão e aí eu poderia adicionar os documentos aqui embaixo, outros documentos. Aí eu adicionando um documento e aí quando eu adicionasse aparecendo aqui embaixo, né?

  
  

### **00:12:10**

  

**Erika Miwa Takahama:** Só que aqui vai ficar a lista de todos os documentos.

**Luiz Morais:** M.

**Erika Miwa Takahama:** Essa é a minha preocupação, porque eh na verdade, deixa eu voltar, perdão. Eh, a ideia de ter colocado aqui para adicionar os documentos é que ele vai ver só o que ele precisa analisar e aí adicionar os anexos que ele precisa, né, o analista.

**Luiz Morais:** M.

**Erika Miwa Takahama:** Só que nessa visualização que a gente tem agora, que a gente descobriu que tem essa aba aqui de documentos, vai aparecer todos os documentos da pessoa e aí não necessariamente ela vai ter que analisar todos esses daqui, né?

**Luiz Morais:** Uhum.

**Erika Miwa Takahama:** Vai ser só o de residência ou só o de renda ou ou outro? Pode falar.

**Luiz Morais:** Beleza. Por que fica aqui?

**Erika Miwa Takahama:** É, mas eu entendo seu ponto também tô indo.

**Gustavo Akira Uekita:** Eh É só só um ponto sobre

**Erika Miwa Takahama:** Ne.

**Gustavo Akira Uekita:** os status, tá pessoal? É bem difícil a gente saber qual o status tá sendo de um documento, especificamente em document, porque, por exemplo, eh, normalmente a gente não salva o se já foi verificado ou não, ou se vai, a gente também não vai salvar se já vai teve uma análise assistida em cima daquele

  
  

### **00:13:17**

  

**Luiz Morais:** Eu acho que esse status vai puxar da status da tarefa,

**Gustavo Akira Uekita:** documento. É,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** mas como você vai correlacionar com os documentos que já vieram do outro? Então,

**Luiz Morais:** Tem que ver.

**Gustavo Akira Uekita:** fica bem difícil.

**Luiz Morais:** É, tem um tem um gap aí também.

**Gustavo Akira Uekita:** Porque, tipo, se você for ver, né, eu até entendo a ideia dos status, acho até legal, mas tipo, quando você vai analisar, você vai ter que resolver esse gap, que é a análise assistida não, tecnicamente não mexe nada em document, ela não tem, na verdade, não tem nem correlação, né,

**Luiz Morais:** Então, pelo que você tá falando,

**Gustavo Akira Uekita:** além do que o analista foi lá,

**Luiz Morais:** vai separar decisões de documentos.

**Gustavo Akira Uekita:** porque atualmente é separado, né, porque documento tecnicamente ele ele é um insumo para análise, né? que eu entendi, você só a análise só mexe no subrecurso da LAPC.

**Luiz Morais:** É, tá meio misturado,

**Gustavo Akira Uekita:** Aí o pessoal

**Luiz Morais:** meio separado. Acho que realmente a gente precisa de uma

**Gustavo Akira Uekita:** porque é porque tipo assim, se você só mexer na lap,

  
  

### **00:14:10**

  

**Luiz Morais:** definição.

**Gustavo Akira Uekita:** o document não sabe nem o que aconteceu. Tipo, para document o documento continua da mesma forma e a gente não tem nenhuma alteração, né? Eh,

**Luiz Morais:** É,

**Gustavo Akira Uekita:** aí fica

**Luiz Morais:** talvez separar as decisões da da dos documentos pode fazer sentido. E as decisões que têm documentos pela relação algum tipo de link, todas as decisões vão ter algum tipo de documento? Ica, você sabe se assim no contexto do backfice alguma decisão assistida, vai ser só um approve que não tem a ver com o documento?

**Erika Miwa Takahama:** Mas calma, é que quando você fala documento, você tá querendo dizer o quê? O documento que o cliente anexou ou o documento que o analista vai anexar?

**Luiz Morais:** Isso, qualquer um. E além disso teria, porque assim, nós estamos no portal de operações, nós estamos vendo pela nossa perspectiva de residência, mas nós estamos num portal que não é ser só nosso, eh é uma eh atividades que na verdade estamos chamando também um alto nível de decisões assistidas. Essas labels pode até mudar futuramente, mas são decisões de aprovar, reprovar alguma coisa. Será que existe ou hoje ou depois a possibilidade disso se estender para além de documentos ser algum tipo de decisão?

  
  

### **00:15:25**

  

**Luiz Morais:** eh eh que não tenha relação com o documento. Se for,

**Erika Miwa Takahama:** Já tem,

**Luiz Morais:** faz sentido a gente separar em abas,

**Erika Miwa Takahama:** né?

**Luiz Morais:** as abas tesques ou decisões e as abas documentos.

**Erika Miwa Takahama:** Já tem. Porque vistoria é isso. Vistoria aqui você não tá analisando um documento,

**Luiz Morais:** Não,

**Erika Miwa Takahama:** você tá analisando.

**Luiz Morais:** ele não tem documento, né? Boa. Ó, então a gente não pode misturar tudo com documento. Realmente tem que ser, tem que ficar claro essa separação entre uma decisão assistida e um documento que pode ter relação com a decisão assistida ou não. Então, realmente faz sentido as duas abas, né? A primeira aba, tesques ou decisões e a outra aba,

**Erika Miwa Takahama:** Exato.

**Luiz Morais:** documentos. E aí em algum momento tem alguma relação ali, essa decisão teve relação com esse documento. A gente tem algum link ali, né?

**Gustavo Akira Uekita:** Tam

**Mateus Alcova:** É, já tem o link, né,

**Luiz Morais:** Já isso

**Mateus Alcova:** na na no a relação da análise com a com

**Luiz Morais:** é

**Mateus Alcova:** a decisão ali do doc tá na listagem ali, né?

  
  

### **00:16:24**

  

**Mateus Alcova:** Ele vai ficar salvo. Daí quando a gente aprovar a análise a prova, que a gente aprova ali é uma análise, né? E aí ele com os docs.

**Luiz Morais:** isso. No final das contas, eu acho que a gente vai seguir com o que a gente tá fazendo e vai criar uma outra aba de documentos que tanto vai

**Mateus Alcova:** Perfetto.

**Luiz Morais:** aparecer lá na busca da LAP quanto aí e provavelmente vai ser a mesma lista de documentos,

**Erika Miwa Takahama:** Exato. É isso.

**Luiz Morais:** né?

**Erika Miwa Takahama:** Só que aí a gente só vai precisar adicionar um botão pra gente conseguir adicionar manualmente um documento novo que é pro

**Luiz Morais:** Agora uma pergunta já de gente chato.

**Erika Miwa Takahama:** analista.

**Luiz Morais:** Se alguém adicionar um botão aí, ele vai lá paraa decisão assistida ou não? Já, já, já. Como ele tá adicionando só anexo, só como

**Mateus Alcova:** Não, acho que vai vir uma uma modal aí, né, Érica, para adicionar em tela aí mesmo,

**Luiz Morais:** anexo.

**Erika Miwa Takahama:** É, eu acho que eu não entendi a pergunta,

**Mateus Alcova:** né?

**Erika Miwa Takahama:** mas assim, quando ele clica aqui nesse adicionar documento, viria esse daqui, eh, que aí na verdade,

  
  

### **00:17:21**

  

**Luiz Morais:** Vamos,

**Erika Miwa Takahama:** deixa

**Luiz Morais:** porque ele mesmo adiciona o comprovante de residência da pessoa, ele pode. E aí esse comprovante de residência teria que ir lá paraa decisão também.

**Erika Miwa Takahama:** é porque vai ficar tudo documents,

**Luiz Morais:** ou isso não é possível.

**Erika Miwa Takahama:** né? Então, mostraria nos dois lugares.

**Luiz Morais:** Mas essa decisão ela não é pré-requisito para alguma política,

**Erika Miwa Takahama:** Ah,

**Luiz Morais:** né?

**Erika Miwa Takahama:** calma, calma. Acho que talvez eu não entendi mesmo a pergunta. Decisões ou

**Luiz Morais:** Vamos supor que ele mesmo vai adicionar um comprovante de residência.

**Erika Miwa Takahama:** documentos?

**Luiz Morais:** Aí ele adicionaria por onde? Lá por essa tarefa ou pelo docum?

**Erika Miwa Takahama:** Quem que faria isso que você tá falando?

**Mateus Alcova:** O consultor

**Luiz Morais:** o analista consultor.

**Erika Miwa Takahama:** É que o consultor ele não adiciona documento,

**Mateus Alcova:** Так.

**Erika Miwa Takahama:** tá? Eh,

**Luiz Morais:** Ah, então

**Erika Miwa Takahama:** ele adiciona eh eh por isso que eu coloquei anexos,

**Luiz Morais:** beleza.

  
  

### **00:18:04**

  

**Erika Miwa Takahama:** ele adiciona prints de Detran, de Google Maps,

**Luiz Morais:** Ah, então coisas

**Erika Miwa Takahama:** de arquivos de É, exato. Não é o documento do cliente que ele tá colocando no futuro,

**Luiz Morais:** diferentes.

**Erika Miwa Takahama:** quando tiver comercial, aí sim eles fazem esse papel de pegar o documento com a pessoa e anexar

**Luiz Morais:** Entendi. Então aí não precisa preocupar com isso agora. Então, pelo que eu entendi, a gente seguir com essa tesque aí e não sei se agora ou depois a gente fazer essa implementação de documentos,

**Erika Miwa Takahama:** É, eu eu só acho que é o alcovo,

**Luiz Morais:** né?

**Erika Miwa Takahama:** né, que você ia puxar essa essa parte do anexo aqui, tá?

**Mateus Alcova:** Isso sim,

**Erika Miwa Takahama:** Você você pode dar um fazer as outras coisas primeiro, deixar isso aqui por último,

**Mateus Alcova:** com certeza. Eu tô depois na dele ali, a gente fala certinho onde eu tô ali.

**Erika Miwa Takahama:** tá?

**Mateus Alcova:** Mas é, eu tô tava até aguardando a definição sobre isso

**Erika Miwa Takahama:** Tá, porque eu vou só falar com os PM,

**Mateus Alcova:** mesmo.

**Erika Miwa Takahama:** falar com a minha a Rafa também para ver se ela tem uma outra ideia que seja mais fácil, talvez.

  
  

### **00:18:56**

  

**Mateus Alcova:** Beleza.

**Erika Miwa Takahama:** E aí a gente já bate isso com formalização também, tá? Tá um caos esse assistir. Ai, meu Deus.

**Luiz Morais:** Tô apresentando. aqui apresentando board. Começa lá na onde foi da esquerda? Da direita da direita da

**Thiago Lobo Da Silva:** Boa.

**Luiz Morais:** esquerda.

**Thiago Lobo Da Silva:** Eh, passei a ter cinco ontem para Code Review. Ã, acho que tá, vocês deram uma olhada já, é a parte do do esquema ali do da política de decisão, mais o tópico. E tô puxando T6 ali já. Começando ela agora sem impedimentos.

**Gustavo Akira Uekita:** Oh. M.

**Mateus Alcova:** Boa. No lado do backoffice, pessoal, eh, basicamente é bem rápido criar ali o que foi feito, né, eh, da Tab e tudo mais. E aí eu já comecei a me integrar com end point de Trust daí para de acordo com a LAP, né, requisitar ali os cards, né, os documentos em si que vai renderizar ali, tá? Eh, e aí eu tô já tô integrando com esse end point aí. Ontem o Luiz me mandou algumas lápis de exemplo, eh, que tem documents, né?

  
  

### **00:20:37**

  

**Mateus Alcova:** Eu só não sei se o gatilho tá servindo para tudo daí. Será, Luiz? Se a gente disparar eh o Resident lá, o no PHman já define a tesque de backofice, será para todos os tipos de produto ou só tá em auto equity, sabe na lap? Eu preciso testar aqui.

**Luiz Morais:** Oh.

**Mateus Alcova:** Eu vou vou enviar um p agorinha.

**Luiz Morais:** Ó, essa parte aí teve uma mudança. Eh, o Marcelin inclusive comentou no PR,

**Mateus Alcova:** Certo.

**Luiz Morais:** eu tive que colocar a tese do block. Aí daqui a pouco eu explico porque vou ter que fazer uma explicação um pouco mais extensa,

**Mateus Alcova:** Aham.

**Luiz Morais:** viu?

**Mateus Alcova:** Tá bom.

**Luiz Morais:** Respondo.

**Mateus Alcova:** Beleza.

**Luiz Morais:** Beleza, fechou parte?

**Mateus Alcova:** Fechou. Aham. Acho é mais isso. É mais integração ali agora.

**Luiz Morais:** Tá aqui.

**Mateus Alcova:** Всё.

**Gustavo Akira Uekita:** tá falando mudo. Opa, boa. Eh, basicamente ontem a gente já terminou a parte da implementação do back end para documentos de renda.

  
  

### **00:21:50**

  

**Gustavo Akira Uekita:** Já testei o flux staging, já tá aceitando documentos, já tá aceitando documentos independentes, já tá com guardando a tag, que é ã road secundári renda primária ou secundária, né, que é renda variável, renda fixa. Eh, já tá voltando com o a profession, tá tudo funcionando certinho. Agora eu tô mexendo no front end, já tenho code, eu já coloquei em code review o essas duas tarefas de adicionar profession, tanto no skeleton quanto no contexto. E já vou pegar outras tarefas para fazer também. Ontem a gente colocou também a parte de política, né? A gente abriu a o chamado para Transúor para fazer um novo driver para documentoscopia de de documentos não estruturados, né? Eu verifiei aí, agora tá na mão transunion e a gente vai precisar fazer um inersch que provavelmente eu vou puxar depois.

**Luiz Morais:** Boa. Que bom, né, que já adiantou a questão da política.

**Gustavo Akira Uekita:** Graças a Deus. Yeah.

**Luiz Morais:** Deixa eu sóar aqui porque ontem eu atuei nessa daqui inicialmente na de criação da tesque de decisão assistida. Tá até em blocos aqui que orquestrador.

  
  

### **00:23:24**

  

**Luiz Morais:** Levantei o Bertolino. Bertolino. Bertolino. Estava criando as tesques manualmente, fazendo a sequência de requisições. Aí ele compartilhou comigo os curvs. Eu até compartilhei com Alcov que ele vai precisar também. E usei esses curvs como referência para fazer a criação da tesque de de decisão automática. Abre. cheguei a abrir um PR, ã, e o no próprio PR, o Marcelino passou que tinha acabado de refinar outra forma, outro novo fluxo em que essa criação da teste de decisão ia ficar fora do orquestrador. Eh, como eles tinham feito recém a gravação, os documentos não tinham sido liberados ainda, eu coloquei a tesclock e aí já puxei essa de realizar. Não, desculpa. Essa daqui de integrar modal de aprovação com protótipo. Eu verifiquei lá que dava para fazer, tinha muita dependência. Já puxei essa daqui, fiz o plano, implementei, abri um draft PR. Eh, tô revisando aqui, mas o Marcelinho passou o conseguiu liberar uns documentos para mim, dois documentos, uma doc explicando no fluxo, parte entre outras coisas e uma planilha. com a os steps também do fluxo.

  
  

### **00:24:49**

  

**Luiz Morais:** Então agora eu vou verificar se não faz mais sentido eu voltar e já desbloquear essa daqui da criação de tesques. Eh, mas eu tô com esses dois drafts aqui. Hum. Então, já entrando na resposta do Alcova, aí mudou tudo. Alcova mudou tudo. Eu tinha criado lá no parte de um orquestrador em que ele já cria os steps, né? Aquele step que vai pro próximo step, tudo isso já tava até pronto para criar o step de residência. Eh, eu só incluí lá para na hora que vai criar o step, ele ficar escutando se quando chega gray zone, se criar gray zone e criar test. H, e aí nessa criação de tes que eles faziam algumas consultas e tudo que ia envolver o que você perguntou, mas como agora mudou tudo, vou compartilhar o documento contigo se quiser dar uma olhada, mas para você não ter que envolver muito, eu acho que eu vou priorizar logo essa daí e assim que tiver uma definição desse novo fluxo, eu já te passo também. Mas pela o olhar rápido que eu passei no documento, parece que simplificou bastante, então parece que vai ficar até mais tranquilo, viu? Eu não sei se respondi totalmente a tua pergunta ou se teria algum ponto ainda, qualquer

**Mateus Alcova:** Não, acho que é mais isso mesmo.

  
  

### **00:26:04**

  

**Luiz Morais:** coisa.

**Mateus Alcova:** Então, será que a aquela análise aquele curve para disparar um post para análisis ainda dá certo, né? Com residência resident proof ali, será que dá bom?

**Luiz Morais:** Raz, eu acho que por enquanto você vai conseguir testar,

**Mateus Alcova:** Tá, deixa eu vou vou disparar aqui

**Luiz Morais:** mas eu confesso que eu não terminei de ler, eu não terminei de ler tudo aqui. Eu,

**Mateus Alcova:** agora.

**Luiz Morais:** uma coisa que eu tô eh para priorizar é a definição de se a gente vai conseguir colocar dados na tesques que vão ser consultados. Ou seja, na hora que vai criar tesquec,

**Mateus Alcova:** Aham.

**Luiz Morais:** se é eu que consulto um trush e persisto lá no em algum tipo de payload da tesque para que você leia ou se toda vez que você vai ler você vai ficar puxando dessa tesque. Vou priorizar essa definição aí,

**Mateus Alcova:** Beleza.

**Luiz Morais:** viu?

**Mateus Alcova:** Eu acho que isso já tá automático lá que o pessoal fez, tá? Eu nem fiz nada de request ainda. A única request que eu vou fazer é quando entra na tela mesmo ali e renderiza aqueles cards.

**Luiz Morais:** Tu vai bater no exter naquela lista de external ID,

  
  

### **00:27:07**

  

**Mateus Alcova:** Eh,

**Luiz Morais:** trazer a lista de documentos,

**Mateus Alcova:** isso,

**Luiz Morais:** né,

**Mateus Alcova:** exatamente.

**Luiz Morais:** da

**Mateus Alcova:** É a única request que eu vou ter que desenvolver,

**Luiz Morais:** lap.

**Mateus Alcova:** entendeu? O que eu tô fazendo aqui e o restante é tudo que CJ2 já implementou, sabe? De pegar a tesque lá na lap e tudo mais.

**Luiz Morais:** É, agora você, se você bater na Lápis, você tem que ter o a relação se a o documento da Lap já foi aprovado. reprovado ou não, né? Aí tem que ver essa parte aí que essa parte essa informação não tem no end point de trust. Aí tem que ver se já tá na no na lap nas informações que vem da lap e se já tem o documento lá, porque se o documento já tá lá também não faz muito sentido bater em trust, já que você tem que ir na lap para saber se tá aprovado ou reprovado para renderizar informação, né?

**Mateus Alcova:** Ehm É, então aí que entra uma separação de domínios, eu acho, Luiz, que o Gustavo me explicou também. É tipo o a parte de tesques, que é são as análises ali da Lap, ela analisa a decisão assistida ali e tem relação com os doc, sim.

  
  

### **00:28:18**

  

**Mateus Alcova:** Só que aparentemente a listagem daquele card, eh, aqueles cardzinhos que precisa listar, eh, seria ideal eu pegar em trush aparentemente, sabe? Tipo, o Gustavo fez isso lá em e ele pegou de inspection, por exemplo, aquela vai pegar em inspection, aquela informação. Eh, então cada local ali pega de um de uma parte específica. Eh, mas eu eu vou analisar melhor isso aí mesmo,

**Luiz Morais:** Boa.

**Mateus Alcova:** tá? Tá um pouco confusa isso, né? Da onde eu vou pegar?

**Luiz Morais:** Tem alguns gaps aí, né? principalmente que teve essa mudança. Eu vou até deixar essa outra pausada logo e vou priorizar isso porque a gente já fecha esses gatos.

**Mateus Alcova:** Aham.

**Luiz Morais:** Tô ver se talvez até o final do dia a gente já fecha tudo isso aí.

**Mateus Alcova:** Fechou.

**Luiz Morais:** Eu já fecho o meu PR também.

**Mateus Alcova:** Eu vou dar uma vou conversar aqui com o Marcelinho também para entender

**Luiz Morais:** Não boa. Vou compartilhar o material que ele me passou.

**Mateus Alcova:** melhor.

**Luiz Morais:** Só não compartilhei porque ele já me passou depois do horário bastante ontem. tá mandando mensagem para o cor vai entrar

**Mateus Alcova:** Ah, não, tranquilo.

  
  

### **00:29:17**

  

**Luiz Morais:** na me passou dois aqui.

**Mateus Alcova:** Ah, então beleza. Ele já passou algo para você, então eu aguardo aqui. Eu não vou mandar não.

**Luiz Morais:** Tem um terceiro que tava aguardando a liberação em DM.

**Mateus Alcova:** Beleza.

**Luiz Morais:** Acho que vai

**Mateus Alcova:** Beleza, mano. Foi

**Luiz Morais:** começar mais alguma coisa, pessoal?

**Mateus Alcova:** chato.

**Gustavo Akira Uekita:** Ah,

**Luiz Morais:** Fechou,

**Gustavo Akira Uekita:** eu só eu só ia perguntar como,

**Luiz Morais:** né?

**Gustavo Akira Uekita:** como vocês estão fazendo para pegar a LAP, né? Porque, por exemplo, ã, para vocês pegarem as informações de Trush, por exemplo, vocês vão bater com a lapsão diferenciar os os document manager? Vocês vão pegar só os grayone e se tiver mais de um grayzone, vocês vão pegar os dois?

**Mateus Alcova:** Então acho que daí tem uns filtros lá no end point, não tem? Eh,

**Gustavo Akira Uekita:** Em trust a gente não tem filtro quanto no external. É por causa do external ID, né?

**Mateus Alcova:** tá e

**Gustavo Akira Uekita:** Aí só quando você pega pelo external ID, você só filtra pelo external ID e já era.

  
  

### **00:30:12**

  

**Mateus Alcova:** ponto. E já era. Já é o filtro, né?

**Gustavo Akira Uekita:** É,

**Mateus Alcova:** É,

**Gustavo Akira Uekita:** se o document manager, eu acho que a gente tinha outro filtro que tanto que eu acho que vai te passar daqui a pouco.

**Mateus Alcova:** mas

**Luiz Morais:** na criação da AC eu não tô pegando por aí, não tô fazendo consulta. eh,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** pode mudar esse fluxo novo, mas o que eu já tinha até feito, tava até em PR lá, eh, lá no orquestrador, no back end,

**Gustavo Akira Uekita:** Угуm.

**Luiz Morais:** tem uma parte em que eles fica controlando os steps e na hora que controla o step de residência, eh, ele fica escutando quando o resultado vem e aí ele filtra. Se for Grayzone, aí ele cria a action, ele já fica escutando nesse ponto lá do orquestrador, porque o resultado do que acontece no edit vai passar lá pelo orquestrador. Aí ele só checa a residência, se for cria a decisão assistida. provavelmente vai ser parecido, só que em outro ponto, eles vão fazer externo ao orquestrador.

**Gustavo Akira Uekita:** Assim é

**Luiz Morais:** Aí no próprio momento onde o orquestrador conhece esse resultado do que aconteceu com o edit e

  
  

### **00:31:06**

  

**Gustavo Akira Uekita:** só

**Luiz Morais:** vai ser criada essa action e aí que vai ser consultado. Tô fazendo consulta direta no nos documentos aqui.

**Gustavo Akira Uekita:** que meu O único medo é que, por exemplo, quando você vai fazer uma pesquisa em trust,

**Luiz Morais:** Nós

**Gustavo Akira Uekita:** você não tem como saber exatamente se aquele se aquela manager foi de um comprovante ren residência diretamente sobre os filtros, sabe? Tipo,

**Mateus Alcova:** Ah, aquela. Ah, entendi agora o ponto.

**Gustavo Akira Uekita:** é comprar porque a

**Mateus Alcova:** Eh,

**Luiz Morais:** lá no orquestrador tem.

**Mateus Alcova:** nossa,

**Luiz Morais:** Lá no orquestrador tem. Então, talvez o ponto seja certo mesmo,

**Gustavo Akira Uekita:** a

**Luiz Morais:** ó Cova, porque pelo orquestrador ele sabe que é residência, porque ele tá recebendo uma resposta do que aconteceu com de residência e também Jon Przone

**Mateus Alcova:** mas eu tenho algum,

**Gustavo Akira Uekita:** é Salvador.

**Luiz Morais:** aí

**Mateus Alcova:** ele salva algum doc ID lá. É isso. Eu não vi isso lá em

**Luiz Morais:** não, ele trabalha com o lead. Eu vou Ele

**Gustavo Akira Uekita:** É porque senão a gente vai ter que fazer alguma marcação aqui dentro de casa,

  
  

### **00:32:00**

  

**Mateus Alcova:** análise.

**Gustavo Akira Uekita:** que aí a gente salva alguma marcação

**Luiz Morais:** trabalha com o leader. Aí a partir do leader tem que cruzar. Então realmente a não fica com não.

**Gustavo Akira Uekita:** trade.

**Luiz Morais:** Mas é o o doc tiver relacionado ao external ID da Láp, ele é é esse cara

**Gustavo Akira Uekita:** várias coisas, porque tipo,

**Luiz Morais:** aí.

**Gustavo Akira Uekita:** ã, no mesmo fluxo, né, que a gente tem compra de renda, a gente tem compra de residência também. Então, a gente tem dois tons diferentes dentro de tro com o mesmo externo ID, porque é o mesmo lap,

**Mateus Alcova:** Cara,

**Gustavo Akira Uekita:** tá?

**Mateus Alcova:** seria bom colocar uma marcação eu acho, cara.

**Gustavo Akira Uekita:** Então,

**Luiz Morais:** É

**Gustavo Akira Uekita:** beleza,

**Mateus Alcova:** Putz.

**Gustavo Akira Uekita:** a gente pode fazer uma marcação aqui dentro de casa, não tem problema, mas aí a gente precisa marcar aqui dentro de trch que a gente precisa. exemplo,

**Luiz Morais:** uma tag. Não tem tag

**Gustavo Akira Uekita:** quando é um comprob a é que assim,

**Mateus Alcova:** Что?

**Gustavo Akira Uekita:** tem duas formas de fazer isso.

  
  

### **00:32:54**

  

**Gustavo Akira Uekita:** A gente pode ou fazer uma,

**Luiz Morais:** não.

**Gustavo Akira Uekita:** a gente pode salvar um metadado dentro de trust para colocar lá, ah, eh, isso daqui é um, é uma a gente fez esse daqui é de manager, de comprovante de renda, comprovante de residência, esse daqui é de ah documentos estruturados, né? a gente pode colocar esse metadado. Isso já resolveram o nosso problema por causa que a gente poderia colocar um filtro em cima disso e a gente fazia um, a gente colocava um index e já conseguiria uma uma resposta mais fácil. ou a gente,

**Luiz Morais:** Mas o índice no

**Gustavo Akira Uekita:** oi.

**Luiz Morais:** metado.

**Gustavo Akira Uekita:** Ou a gente colocaria uma uma variável fora.

**Luiz Morais:** É no o índice no metado.

**Gustavo Akira Uekita:** Aí a gente sim,

**Luiz Morais:** escrito ser melhor

**Gustavo Akira Uekita:** e pensando na escrit mais mais demorado,

**Luiz Morais:** fora.

**Gustavo Akira Uekita:** mas só que pensando em não modificar os o request response que já existem podia ser mais fácil.

**Luiz Morais:** Como já existe um índice pelo external ID, o cara quando ele chegar nessa lista para saber se é o tipo de se foi se foi residência, renda, etc., ele já tem filtrado por um índice, né?

  
  

### **00:34:01**

  

**Luiz Morais:** Aí pode não fazer sentido não ter um segundo índice.

**Gustavo Akira Uekita:** É,

**Luiz Morais:** Aí já primeiro índice ele já

**Gustavo Akira Uekita:** é por causa que já,

**Luiz Morais:** filtrou.

**Gustavo Akira Uekita:** é, é verdade, a gente já tem um bloco só, então é mais

**Luiz Morais:** Eh, esse segundo filter vai fazer provavelmente ali entre no máximo cinco itens.

**Gustavo Akira Uekita:** rápido.

**Luiz Morais:** Então vai ser um um pode não precisar de

**Gustavo Akira Uekita:** Sim. É isso, é verdade. Mas aí a gente realmente precisa fazer essa essa atividade, tá pessoal? Porque senão vocês vão ter que bater em document para descobrir cada tipo de documento e não vai ser muito legal não. Imagina,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** tipo, o cara tem cinco documentos com P manager, pra cada uma das cinco, você tem que fazer pelo menos duas sequests, Porque uma é, uma é para você pegar a lista, outra ser para cada item. ia ficar bem ruim, mas era só isso a minha dúvida mesmo, porque aí beleza, a gente adiciona essa atividade nesse épico para facilitar a vida de de

**Luiz Morais:** que vocês acham?

**Gustavo Akira Uekita:** vocês.

**Luiz Morais:** Que vocês acham da gente abrir essa tesca aí?

  
  

### **00:35:05**

  

**Luiz Morais:** Tentar pelo menos mais à tarde pra gente dar uma olhada nesse novo fluxo e a gente entender se esse novo

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** fluxo já vai, por exemplo, ter relação com doc ID, DO ID. Se tiver, aí não é mais necessário colocar essa teste, mas se ele trabalhar só com a láp aí vai ser necessário.

**Gustavo Akira Uekita:** Sì.

**Mateus Alcova:** É, provavelmente ele só vai trabalhar com a Lap mesmo, eu acho.

**Luiz Morais:** É, provavelmente, né? Porque ele é mais

**Mateus Alcova:** Provavelmente é.

**Luiz Morais:** diagnóstico.

**Mateus Alcova:** E aí com a Lap eu vou ter que ir atrás do desses IDs de plataforma.

**Luiz Morais:** Fazer essa consulta aí.

**Gustavo Akira Uekita:** É,

**Mateus Alcova:** É.

**Gustavo Akira Uekita:** é o único problema porque a lá tem pode ter um monte de coisa dentro de três,

**Luiz Morais:** Boa.

**Gustavo Akira Uekita:** é um monte de análise.

**Luiz Morais:** Vai ter tudo que passa biometria, documentoscopia,

**Gustavo Akira Uekita:** Tipo,

**Luiz Morais:** residência,

**Gustavo Akira Uekita:** o o só de só de documentoscopia,

**Luiz Morais:** renda.

**Gustavo Akira Uekita:** provavelmente num fluxo vai ter três, que é a de documentos estruturados,

**Mateus Alcova:** M.

**Gustavo Akira Uekita:** né, que é o cara, é um documento de identidade do cara, depois vai ter um compramante de renda e residência. Então, normalmente o cara vai ter mais três dons para ir para ir para decisões assistidas

**Mateus Alcova:** Não entendi.

**Gustavo Akira Uekita:** ainda.

**Luiz Morais:** É nessas confasí que o post seria bem mais performado.

**Gustavo Akira Uekita:** Ah, sim.

**Luiz Morais:** Fazer uma quzinha assim, ele já trazia só o importa aí. Mas beleza, eu acho que agora é a gente partir para para ver como vai ficar isso daí. Provavelmente vai precisar dessa tesc que que do novo fluxo aí, né?

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Fechou,

**Gustavo Akira Uekita:** Boa.

**Luiz Morais:** né?

**Mateus Alcova:** Fechou, galera. Valeu.

**Gustavo Akira Uekita:** Fechou.

**Mateus Alcova:** Então, e Luiz, você me envia lá o que o Marcelinho te mandou, por favor?

**Luiz Morais:** Já te vi agorinha.

**Mateus Alcova:** Valeu,

**Gustavo Akira Uekita:** Valeu, pessoal.

**Mateus Alcova:** valeu galera.

**Luiz Morais:** Valeu, pessoal.

**Gustavo Akira Uekita:** Tá.

**Luiz Morais:** Até mais. M.

  
  

### **A transcrição foi encerrada após 00:36:50**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
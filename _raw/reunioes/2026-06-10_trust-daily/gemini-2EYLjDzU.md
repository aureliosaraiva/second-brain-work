# ð Observações  

 jun. 10, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA2MTBUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?usp=drive_web&tab=t.e5hb67muohrg) 

  
  

### Resumo

Reunião abordou consistência do reconhecimento óptico de caracteres e refinou a arquitetura do orquestrador com decisões estratégicas.  
  
**Análise de reconhecimento óptico**  
Discussões sobre inconsistências do Serasa destacaram a natureza não determinística da extração de dados. A equipe avalia reportar tais comportamentos inesperados ao fornecedor.  
  
**Refinamento do orquestrador**  
Abandonou-se a ideia de propriedades customizadas em favor de ajustes específicos por unidade de negócio. O orquestrador centralizará apenas identificadores e fluxos de chamadas.  
  
**Alinhamento sobre acoplamento**  
Surgiu preocupação sobre componentes conhecerem regras de negócio, gerando acoplamento indesejado. Decidiu-se consultar liderança técnica para validar se a estratégia atual deve ser mantida ou isolada.

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Analisar caso Serasa: Analisar o caso do Serasa reportado pelo Thiago sobre a falta do numero de registro.
  - \[Gustavo Akira Uekita\] Conversar com Aurelio: Conversar com Aurelio sobre as configuracoes e customizacoes do orquestrador.
  - \[Luiz Morais\] Verificar erro mobile: Verificar o erro de tela branca no mobile relatado anteriormente.
  - \[Gustavo Akira Uekita, Luiz Morais\] Analisar estrategia orquestrador: Analisar a viabilidade da estrategia de configuracoes e customizacoes proposta para o orquestrador.

  
  

### Detalhes

  - **Determinismo do OCR e questões do Serasa**: Thiago Lobo Da Silva questionou se o processo de OCR é determinístico, ou seja, se gera resultados consistentes para o mesmo documento. Gustavo Akira Uekita explicou que, embora a mesma foto deva resultar na mesma extração, variações na qualidade da imagem ou nos ângulos podem alterar os resultados ([00:00:00](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.jwdc57txua2w)). Foi mencionado um caso onde o número de registro, que é obrigatório, não foi extraído, e Gustavo observou que, embora raro, o Serasa pode apresentar comportamentos não determinísticos, podendo adicionar ou remover campos em diferentes execuções ([00:03:14](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.ue760vy58h57)). A equipe considerou a possibilidade de reportar essas inconsistências ao Serasa ([00:04:05](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.5j4rgl6k9346)).
  - **Planejamento de Propriedades Customizadas**: Gustavo Akira Uekita informou que, após conversas com a equipe de extração, não há planos para implementar propriedades customizadas (custom props) da maneira originalmente imaginada. Gustavo propôs manter textos fixos e realizar modificações baseadas em Unidades de Negócio (BU), solicitando a opinião da equipe antes de definir essa estratégia ([00:04:05](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.5j4rgl6k9346)).
  - **Atualizações de Thiago Lobo Da Silva**: Thiago Lobo Da Silva relatou que o pull request 281 está em revisão de código, tendo recebido comentários de Cova e Luiz Morais sobre os limites do corpo da requisição ([00:05:22](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.dxu5vf2k21kd)). O mapeamento do arquivo de configuração do Serasa está quase completo, e Thiago planeja entregar o documento para a equipe de fraude realizar as validações da política. Thiago também iniciou a tarefa 2816 para obter contexto, e Gustavo Akira Uekita moveu essa tarefa para a etapa de validações ([00:06:27](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.2ojf3qzdness)).
  - **Atualizações de Luiz Morais**: Luiz Morais comunicou que um pull request está em revisão de código, mas aguarda validação no ambiente de staging referente ao orquestrador. Luiz completou ajustes de responsividade e layout, porém relatou um problema na pipeline que impede o deploy para staging, exigindo solicitações manuais ([00:07:23](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.n9l9jh708n4h)). Luiz está trabalhando na biometria, investigando um erro de tela branca no mobile e validando a integração do Backend-for-Frontend (BFF) com a Layer (LAP) ([00:08:39](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.1v7ld3mt03n2)).
  - **Atualizações de Gustavo Akira Uekita**: Gustavo Akira Uekita moveu para concluídas as tarefas sobre ajustes de limite de memória, componente de ajuda e tela de upload, após a aprovação de todos os pull requests. Gustavo otimizou uma consulta dupla no serviço de documentos, reduzindo o tempo de execução de 9 a 13 segundos para 1,5 segundos ([00:08:39](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.1v7ld3mt03n2)). Gustavo está finalizando a implementação do orquestrador de estruturas de documentos, com a intenção de abrir as revisões de código até a tarde ([00:10:16](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.796emmhu7ckt)).
  - **Estratégia do Orquestrador e Customização**: Gustavo Akira Uekita compartilhou que a nova premissa é que o orquestrador seja responsável apenas pela configuração da chamada dos widgets, mantendo o padrão de passar apenas identificadores e fluxos, em vez de passar propriedades customizáveis ([00:10:16](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.796emmhu7ckt)). As customizações deverão ocorrer por Unidade de Negócio e produto, e as telas de renda deverão obter as instruções necessárias a partir da Layer (LAP) ([00:11:35](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.6iae67jjyn2y)).
  - **Discussão sobre Comunicação de BUs e Widgets**: A equipe debateu a forma como diferentes Unidades de Negócio comunicarão requisitos de texto ou interface. Luiz Morais questionou se, ao invés de passar texto literal, seria possível passar parâmetros pela Layer (LAP), evitando que os componentes precisem conhecer regras de negócio específicas ([00:13:56](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.ecthqzen1hy5)). Houve uma discussão sobre a aparente falta de utilidade das propriedades customizadas se não puderem ser usadas para comunicação vertical entre componentes ([00:16:15](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.5ge41hbfbglh)).
  - **Preocupações Arquiteturais e Alinhamento com Aurélio**: Henrique Luiz Sousa e Luiz Morais expressaram preocupação com a ideia de componentes precisarem conhecer regras de negócio, argumentando que isso cria um acoplamento indesejado e reduz a flexibilidade ([00:18:20](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.adkdx1h72sjy)) ([00:20:20](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.10rcsuru4pr1)). A equipe concordou que é importante consultar Aurélio para verificar se essa diretriz é definitiva ([00:21:16](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.ilocbw5vb376)). Caso a abordagem seja mandatória, a equipe sugeriu a criação de um serviço para isolar a aplicação dessas configurações, mantendo o componente isolado. Gustavo Akira Uekita comprometeu-se a falar com Aurélio para alinhar a estratégia antes de prosseguir com o desenvolvimento ([00:22:25](https://docs.google.com/document/d/10f91wBL6jGyy-ifRHJ8Xl9lEjNE2NNLRVqj2EYLjDzU/edit?ouid=108913238464406425154#heading=h.qzwl0sfao0qh)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ppPyQsnrlJg_KhAejXJ6DxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 10, 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

  

**Gustavo Akira Uekita:** Não.

**Thiago Lobo Da Silva:** Bom dia,

**Gustavo Akira Uekita:** Bom dia, Thaago.

**Thiago Lobo Da Silva:** mano. Uma dúvida que o OCR ele

**Gustavo Akira Uekita:** Fala, Thaago.

**Thiago Lobo Da Silva:** é determinístico ou não determinístico?

**Gustavo Akira Uekita:** Como assim?

**Thiago Lobo Da Silva:** Tipo, ele pode mudar se chamar várias vezes o mesmo documento, a

**Gustavo Akira Uekita:** Ã,

**Thiago Lobo Da Silva:** extração.

**Gustavo Akira Uekita:** com o mesmo documento, com a mesma com a mesma caracterização, né? Tipo, eh, a mesma foto, não, eu tenho que se manter o mesmo. Caso sejam fotos diferentes do mesmo documento,

**Thiago Lobo Da Silva:** M.

**Gustavo Akira Uekita:** aí pode ser que realmente pode ter um OCR diferente, pode ter resultados diferentes, né? por causa que as fotos podem ter qualidades diferentes, ângulos diferentes e aí o OCR pode ter um um campo a mais, um campo a menos, aí depende.

**Thiago Lobo Da Silva:** Porque o Vine aqui do defim falou que pegou um caso que veio sem o número de registro e é obrigatório pro update na person. Só que quando ele chamou o Struct metadata via Postman, eh ele veio,

**Gustavo Akira Uekita:** Так.

  
  

### 00:03:14

  

**Thiago Lobo Da Silva:** mas o erro cataladog foi na linha que tem o exclamação, exclamação.

**Gustavo Akira Uekita:** Bom, eh, me manda o caso que eu vou dar uma analisada em relação a o próprio Ser,

**Thiago Lobo Da Silva:** Uhum.

**Gustavo Akira Uekita:** o que que pode ter acontecido na chamada, mas eu tava pensando que você tava falando dá certo. E é,

**Thiago Lobo Da Silva:** Ah, tá. Não é porque,

**Gustavo Akira Uekita:** é, é,

**Thiago Lobo Da Silva:** né?

**Gustavo Akira Uekita:** é,

**Thiago Lobo Da Silva:** Foi

**Gustavo Akira Uekita:** é, é, é, é, é muito cara.

**Thiago Lobo Da Silva:** verdade,

**Gustavo Akira Uekita:** Mas assim, em relação ao seras, a gente já teve caso, sim, que a gente mandou e não foi determinístico, tá? Então,

**Thiago Lobo Da Silva:** tá?

**Gustavo Akira Uekita:** possivelmente pode ter sido um erro do Serasa. Eh, tem casos em que que, por exemplo, a gente mandou o mesmo PDF pro Serasa e o Serasa tirou um campo a mais,

**Thiago Lobo Da Silva:** Aham.

**Gustavo Akira Uekita:** um campo a menos em algumas execuções. É raro, tá?

  
  

### 00:04:05

  

**Thiago Lobo Da Silva:** Não faz

**Gustavo Akira Uekita:** A maioria das vezes ele ele tem o mesmo resultado, mas teve uma vez ou outra que realmente teve algumas alguns tipos de diferenças entre,

**Thiago Lobo Da Silva:** sentido.

**Gustavo Akira Uekita:** ah, vem um campo filiar filiação um, filiação dois diferente ou alguma coisa nesse sentido, mas faltar um camp número de registro é bem estranho, vou ser bem sincero.

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** Então é um caso até pra gente ver se a gente não reporta pro Seraz também. Bom dia, Luiz.

**Luiz Morais:** Ja.

**Gustavo Akira Uekita:** Ontem eu ontem eu tava conversando com o pessoal lá de Stration, né? E eles falaram que foi o que eu respondi lá no seu comentário no PR, que basicamente eles não têm muitos planejamentos para colocar custom props, né, do jeito que a gente tinha imaginado. Então eu acho que eu vou fazer uma atividade pra gente manter textos fixos e a gente fazer modificações a partir de BU, mas eu queria saber a opinião de vocês primeiro. aqui já pod compartilhar. Eu ia aproveitar que a gente não tava todo mundo fazer um pré dele, mas vamos fazer um pós nesse um pós

**Thiago Lobo Da Silva:** Угу.

**Gustavo Akira Uekita:** delis.

  
  

### 00:05:22

  

**Luiz Morais:** Bora dele ô. Vamos

**Gustavo Akira Uekita:** Exato. Eh,

**Henrique Luiz Sousa:** Bom dia,

**Gustavo Akira Uekita:** aí eu já explico aí na hora a gente explica tudo certinho,

**Luiz Morais:** deixar

**Henrique Luiz Sousa:** gente.

**Gustavo Akira Uekita:** a gente vê. Bom dia, Henrique. Vamos começar dele, pessoal.

**Henrique Luiz Sousa:** Bora.

**Thiago Lobo Da Silva:** Bora.

**Gustavo Akira Uekita:** Bora então compartilhar minha tela aqui. Vamos começar da direita paraa esquerda. Thaago.

**Thiago Lobo Da Silva:** Boa. Eh, o follow-ups a gente, eu passei um,

**Henrique Luiz Sousa:** Ja.

**Thiago Lobo Da Silva:** acho que foi 281, né, para pra pro de ontem. Daí o o Cova e o Luiz fizeram alguns comentários lá sobre o um DIF no no plural das chamadas,

**Henrique Luiz Sousa:** Sì.

**Thiago Lobo Da Silva:** mas principalmente da do body limit, né? Sem gerar o específico. Daí o follow-up tá em code review, tá? Eh, o mapeamento ali da certa, né? Acho que a trad do arquivo do confl está quase completo.

  
  

### 00:06:27

  

**Thiago Lobo Da Silva:** Só tirei essa dúvida com Akira ali na trad. Aí acho que terminando essa inspeção, deve tá tudo OK e a gente pode entregar o documento paraa fraude lá para eles ver fazerem o as orições da política, né? E pode falar.

**Gustavo Akira Uekita:** Ah, não, não, não falar nada não. Só abr, eu só abri a boca mesmo.

**Thiago Lobo Da Silva:** Perfeito.

**Gustavo Akira Uekita:** Desculpa.

**Thiago Lobo Da Silva:** Beleza.

**Gustavo Akira Uekita:** Tak.

**Thiago Lobo Da Silva:** E aí, final do dia, ontem, peguei a 2816 ali já, que é para ir pegando o contexto aqui e ver se já conseguiu também, tá? Se não tem nenhum stacked ali, mas aí vou, beleza, vou seguir com ela já. E sem impedimentos. É isso aí.

**Gustavo Akira Uekita:** Boa, Thaago. Ah, eu vou mover esse aqui então para validations, tá? Já que a gente já tá fazendo a questão de validação, etc.

**Thiago Lobo Da Silva:** Isso. Boa.

**Gustavo Akira Uekita:** Só para só para representar certinho o estado

**Thiago Lobo Da Silva:** Beleza.

  
  

### 00:07:23

  

**Gustavo Akira Uekita:** dela,

**Thiago Lobo Da Silva:** Perfeito. Obrigado.

**Gustavo Akira Uekita:** mas perfeito. Luís bom dia.

**Luiz Morais:** Bom dia de novo, pessoal. H, esse que está em code review, ele é do edit de, na verdade, esse que eu vi errado, vou trocar. Tem um que tá esperando, mas é de propósito que a gente não pode liberar ainda, tem que validar em stage a questão do orquestrador aí, porque se a gente virar no orquestrador, ele já vai começar a utilizar lá. Então, só só pode quando for usar mesmo. Acho que eu vou colocar até em blocket essa daí. Agora, os que estão em progresse, que é o teste, eh, eu fiz os ajustes de responsividade layout, como eu fiz ontem. Na verdade, tem um PR que acabou de subir, subiu ontem, mas tá com problema na pipe que ele sobe para master, mas não sobe paraa stage. Aí tens que tá pedindo para liberar stage. Eu já reportei para ele isso daí. Eh, para quem manda aí esperar horas para testar, não vai nem sentir, porque o pessoal mesmo vai fazer outro PR lá e vai implantar automaticamente, mas para quem vai testar na hora tem que ficar pedindo para eles.

  
  

### 00:08:39

  

**Luiz Morais:** Ah, aí vou fazer esse outro teste da responsabilidade em stage, mas já estou fazendo toda a biometria até o final, até a aprovação do novo edit. Eh, direitinho. Eh, no web, no mobile, tá tendo uma situação lá, tela branca, um errinho vermelho. Eu vou verificar esse erro no móvel e eu acredito que até a próxima dele, acho que é o 06. F questão do do da diferença que tá no aí. BFF é a mesma coisa. Tá validando o jogo.

**Gustavo Akira Uekita:** Boa, Luiz. Eh, obrigado, Luiz. Eh, da minha parte, pessoal, eu eu coloquei para Doni as tarefas tanto do ajuste limite memória, quanto para o componente de help, quanto a tela de upload. Ontem foram todos os PRs já aprovados. O o Luís e o Thiago já estão vendo, já viram. Ã, eu fiz duas tarefas de quicks que precisava para liberar pro time de top aditivo, que é na parte de Microsoft Tool Kit. E também eu identifiquei uma otimização de querer dupla no em document. Eh, tava acontecendo uma query dupla onde document quando ia fazer o find, ele fazia tanto o count quanto o find os dois juntos todas as vezes.

  
  

### 00:10:16

  

**Gustavo Akira Uekita:** Então o maquer tava demorando de 10 a 13 segundos às vezes. Então end point tava muito devagar. Eu fiz essa otimização, tá? o aberto, uma query agora que demora, antes demorava 9 segundos, agora tá demorando 2 1 segundo e meio. Então teve um ganho significativo e eu tô terminando de implementar o orquestrador de structure document, que é basicamente os life cy as chamadas de sucas, as chamadas de um error e pretendo terminar isso até à tarde para abrir o coach reviews. Beleza, pessoal? Bora pros piders.

**Henrique Luiz Sousa:** ar

**Gustavo Akira Uekita:** Alguém quer começar? Alguém tem mais outro ponto ou posso falar o meu? Beleza? Então, pessoal, eh ontem eu tava conversando com o Marcelinho no final do expediente, ele veio falar sobre as questões do orquestrador. Ã, e do jeito que a gente tinha pensado inicialmente, a gente acreditava que eles iriam passar muitos próprios customizáveis no próprio adquiestrador pra gente nos widgets, certo? Então, basicamente, a gente achava que eles iam customizar a partir do bitform, correto?

  
  

### 00:11:35

  

**Gustavo Akira Uekita:** Essa era uma das premissas que a gente tinha feito dentro do do Instructor, né, principalmente. Ã, eu conversei com Marcelinho, essa não é a ideia. A ideia era é basicamente deixar o orquestrador só responsável pela configuração de chamar os widgets e os widgets tiverem o próprio padrão, né, que é basicamente como eles fazem atualmente com ingestão e biometria, que é só passar o ID, o ID e a LAP. Cadê a Láp, o produto e a e o fluxo. Eh, o que que acontece? Eh, as ideias de customização que a gente tinha das das telas de guideline, etc. Basicamente, eu conversei com eles e a ideia é fazer por tanto por BU e produto, né? Então, a gente pega o BU e o fluxo do produto e a gente faz as customerizações da CELS. Aí a gente teria que ver com cada produto eh o que seria cada customização, quais seriam as instruções, etc. Proit fazer essa essa parte, né, essas customizações, ou seja, o edit saber lidar com e com cada tela, saber o que mostrar a partir dos de informações dentro dele, não passadas diretamente pelo orquestrador.

  
  

### 00:12:50

  

**Gustavo Akira Uekita:** Eh, eu tô falando só o que a gente discutiu ontem, tá, pessoal? Vocês podem, eu não falei que a gente vai fazer nada, eu só fale, eu falei que a gente ia discutir entre o time internamente pra gente ver o que que a gente,

**Henrique Luiz Sousa:** อ

**Gustavo Akira Uekita:** qual a opinião do time e o que que a gente pode fazer em relação a isso, tá bom? E segundo, eh, em relação a telas renda, a gente precisaria também pegar as informações da Lapar que tela a gente ia mostrar, tipo a tela de renda renda fixa, né, que teria o assalariado, o assalariado, pensionista ou o pensionista e tem mais um que eu esqueci o nome. São três. E assim a gente pegaria a partir da LAP já tem pronto. De acordo com o Marcelinho, a gente teria que dar isso com front end depois só pegando pela Lapo BFF. Beleza?

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** Mas aí eu queria saber, eu queria saber a opinião de vocês primeiro pra gente tomar uma decisão como time e também a gente pode discutir

**Henrique Luiz Sousa:** S.

**Gustavo Akira Uekita:** até com Auréo depois a gente conversar um pouco mais sobre isso porque é um ponto bem importante.

  
  

### 00:13:56

  

**Gustavo Akira Uekita:** O que eu proponho pra gente primeiro,

**Luiz Morais:** Что?

**Gustavo Akira Uekita:** terminamos de desenvolver do jeito que a gente tinha planejado primeiro. A gente deixa os textos, os padrões paraa BU, paraa BU específica que a gente tá implementando agora, né, que é a de alto, né, é que são instruções padrões para residência, né? E a gente pensa nas customizações e vai conversando sobre isso pra gente não ter tanto eh nem ter nenhum impacto nas entregas. Eh, agora eu pergunto para vocês, qual é a sua opinião de vocês, o que vocês acham? A e principalmente sobre essa questão de configurações e customizações,

**Luiz Morais:** Akira, antes e me responde só uma coisa. Essa, nessa conversa que tiveram,

**Gustavo Akira Uekita:** ó.

**Luiz Morais:** qual será a forma de comunicação de overde um de uma BU com a outra? Só pela LP? Por exemplo, se a BU quiser, se uma BUA quiser que mande o texto X do botão da tela de biomet, que é mensagem de boasvindas X e a BU Y quizer uma mensagem a tela de boa vinda diferente, eh, eles vão mandar pela informação da LAP.

**Gustavo Akira Uekita:** Não, a gente pegaria pela informação da da intenção, por exemplo, a gente teria a informação da PU pela intenção que elas criaram de gestão, por exemplo.

  
  

### 00:15:16

  

**Gustavo Akira Uekita:** Aí dentro

**Luiz Morais:** Então eles não não poderiam mandar o texto de lá.

**Gustavo Akira Uekita:** de

**Luiz Morais:** a gente teria que fazer algum tipo de es passariam algum tipo de parâmetro e internamente

**Gustavo Akira Uekita:** isso é é tarei internamente.

**Luiz Morais:** o texto tem que ser plegado internamente.

**Gustavo Akira Uekita:** Eh, só para dar um um exemplo, o que que acontece hoje? A gente tem a tela de oferta, né? O que que aconteceu com a tela de oferta? Eles estão criando dois widgets diferentes porque tem a BU muda muito entre um e outro tipo de oferta. Como o nosso é só texto, eh, seria mais fácil a gente fazer esse manuseio dentro de um widget só. Mas aí também pode ser uma uma via, a gente criar mais um mais de um widget

**Luiz Morais:** No. É,

**Gustavo Akira Uekita:** aí.

**Luiz Morais:** mas a minha dúvida nem essa esses detalhes aí mais de de da forma de de exibir um texto ou outro é a forma de passar a BU passar para o nosso ID. Por exemplo, a BU nunca vai poder passar o texto literal pro nosso ID. Cada eu vou passar o texto,

**Gustavo Akira Uekita:** Não faz sentido.

**Luiz Morais:** elas teriam que passar apenas um parâmetro na lap e a partir desse parâmetro na lapso edit ter ali uma

  
  

### 00:16:15

  

**Gustavo Akira Uekita:** É isso.

**Luiz Morais:** lista de textos e a partir desse parâmetro exibir aquela lista. É.

**Gustavo Akira Uekita:** Isso. Pelo menos foi a ideia que eu que eu fiz com Braestorm com Marcelinho, mas eu falei que a gente ia conversar sobre primeiro pra gente tentar entender o qual é o melhor

**Luiz Morais:** E e a constão prop que eles criaram não tem

**Gustavo Akira Uekita:** caminho.

**Luiz Morais:** utilidade.

**Gustavo Akira Uekita:** Hã, não deu para ouvir esse último

**Luiz Morais:** A a custom props, a custom props não tem utilidade.

**Gustavo Akira Uekita:** parte.

**Luiz Morais:** Vão passar o quê? só do orquestrador para pro não

**Gustavo Akira Uekita:** Isso. A custom props, tecnicamente a custom props ela só é chamada a partir do do web pro widget, certo? por causa que quem chama o web,

**Luiz Morais:** Угуm.

**Gustavo Akira Uekita:** o web que chama o widget e por assim vai. As a ideia pelo menos que o Marcelinho conversou com o Aurédio é manter as

**Henrique Luiz Sousa:** Você

**Gustavo Akira Uekita:** custom props mais limpas possíveis pro orquestrador só orquestrar a parte de qual id te chamar em qual horário, né? Pelo menos foi isso que o Marcel

  
  

### 00:17:16

  

**Luiz Morais:** Então não vai vai a ideia é não ter essa comunicação vertical de um edit pro outro

**Gustavo Akira Uekita:** dele.

**Luiz Morais:** eh diretamente pela custom prop só pelo o parâmetro

**Henrique Luiz Sousa:** não

**Luiz Morais:** pela LP. Beleza? Nesse caso, eh, o impacto é mais no,

**Henrique Luiz Sousa:** Não

**Luiz Morais:** nesse widget aí de de eu acho que no, no deh,

**Gustavo Akira Uekita:** Henda.

**Luiz Morais:** no de renda, acho que no de biometria, documentoscopia, nós até deixamos eh esperando se eles mandarem alguma coisa ou não.

**Henrique Luiz Sousa:** fazer

**Luiz Morais:** Só que nesse caso aí eles nunca vão mandar, então não vai fazer sentido, a gente pode até mudar. Só que hoje como não tá usando texto A, texto B, também não tem impacto nessa entrega. a gente pode entregar assim, se algum dias vir, aí a gente implementa essa questão do parâmetro

**Gustavo Akira Uekita:** Ah, sim,

**Luiz Morais:** também.

**Gustavo Akira Uekita:** mas eu queria saber a opinião de todo mundo primeiro pra gente organizar tudo certinho. Por exemplo, Henrique, Thago, vocês t algum vocês têm algum ponto, alguma, alguma consideração? É só eu vou desativado.

**Henrique Luiz Sousa:** Eu

**Thiago Lobo Da Silva:** meu no meu lado.

  
  

### 00:18:20

  

**Thiago Lobo Da Silva:** OK.

**Henrique Luiz Sousa:** tenho eu tenho algumas considerações, sim. Eu acho bem estranho o componente conhecer regra de negócio.

**Luiz Morais:** Eles decidiram. A gente nem decide. Não pode nem decidir nada,

**Henrique Luiz Sousa:** Então,

**Luiz Morais:** né?

**Henrique Luiz Sousa:** eh, aí, Luís, eh, nesse momento é uma,

**Luiz Morais:** Basicamente,

**Henrique Luiz Sousa:** eh, quando a gente tem a discussão interna,

**Luiz Morais:** viu?

**Henrique Luiz Sousa:** vale a gente ter as nossas considerações e voltar com o Aurélio,

**Luiz Morais:** Uhum.

**Henrique Luiz Sousa:** voltar com eles para Ah, para para bater,

**Luiz Morais:** Uhum.

**Henrique Luiz Sousa:** entendeu? A gente tem o direito de não concordar,

**Luiz Morais:** Sim.

**Henrique Luiz Sousa:** é o nosso componente e pode ser que a gente receba um top down no fim e faça isso e beleza, pode. Mas eh é importante a gente expressar a nossa opinião,

**Luiz Morais:** Uhum.

**Henrique Luiz Sousa:** os tradeoffs que a gente encontra e e e repassar.

**Luiz Morais:** É verdade. Nesse caso aí eu acho que vale avaliar. Eu depois da aqui eu vou avaliar que essa informação relativamente nova lá não está claro lá eles deixam a gente usar custom propos.

  
  

### 00:19:15

  

**Luiz Morais:** Não tem nada dizendo que nunca vai ser usado de um edit pro outro. Tá claro ainda nem doc nem no próprio código. Eh,

**Thiago Lobo Da Silva:** M.

**Luiz Morais:** isso aí não.

**Gustavo Akira Uekita:** conversar pode falar

**Luiz Morais:** O que o AKA trouxe não é um uma lista de opções, tipo, você pode fazer do jeito A ou do jeito B. Basicamente ele trouxe não pode fazer desse jeito. Eh, então é algo que realmente,

**Gustavo Akira Uekita:** preparar

**Luiz Morais:** como o Henrique falou, vale avaliar se isso vai causar impacto, vai ser ruim pra gente. Eh, então eu eu vou dar uma analisada nisso. Se vocês puderem também, pessoal, olhar para ver qual é a melhor opção pra gente. Eu não tenho a opinião formada agora por essa questão de comunicar através da Lapsa ter alguma vantagem, né? De repente possa ter alguma vantagem. Acho que vale a uma análise para ver aí. Depois dessa análise a gente propõe porque a princípio parece uma limitação, parece que a gente nunca vai poder comunicar com outro ID, passar nada para ele via custom props ou a gente vai ter que passar via lapar, né, em algum lugar é diferente, não muito convencional. A princípio parece não muito bom, mas vamos analisar.

  
  

### 00:20:20

  

**Luiz Morais:** De repente tem alguma coisa que a gente não tá vendo ainda, né, para ver se vai ser mais tranquilo dessa forma ou se realmente vai ser um

**Henrique Luiz Sousa:** M.

**Gustavo Akira Uekita:** O que a gente falou, a gente alinha

**Luiz Morais:** caminho mais um work around aí para poder se comunicar com os outros vídeos.

**Gustavo Akira Uekita:** melhor.

**Luiz Morais:** E foi isso, a gente propô eh usar assim o custom props, mas se os caras já pensarem uma coisa mais que funciona de outra forma e a gente não tá vendo ainda,

**Gustavo Akira Uekita:** Sim.

**Luiz Morais:** acho que vale aí aberto essa a perspectiva deles.

**Gustavo Akira Uekita:** Eu acho que

**Henrique Luiz Sousa:** Boa.

**Gustavo Akira Uekita:** sim.

**Henrique Luiz Sousa:** Rapidinho, só para eu falar minha opinião também.

**Gustavo Akira Uekita:** Eh,

**Henrique Luiz Sousa:** Eu eu acho ruim o nosso o componente de biometria conhecer regra de negócio de todo mundo

**Gustavo Akira Uekita:** eu coisa na cabeça.

**Henrique Luiz Sousa:** que vai utilizar.

**Gustavo Akira Uekita:** Separar um pouco mais.

**Henrique Luiz Sousa:** Eh eh fica fica estranho para todo mundo que

**Gustavo Akira Uekita:** para ele.

**Henrique Luiz Sousa:** for passar a usar de novo, vai não vai ter essa flexibilidade de de configurar. É a gente que vai ter que ficar mapeando isso e e adaptando, né?

  
  

### 00:21:16

  

**Henrique Luiz Sousa:** Então, não acho que é um bom caminho na minha opinião. Acho que vale a gente bater um papo com o Aurélio aí aqui, se ele tiver acessível por aí, acho que vale você chegar do lado dele ali e falar: "Aur, tem um minuto". E e já bater isso com ele. Eh, não sei se você concorda com o que eu comentei,

**Thiago Lobo Da Silva:** M.

**Henrique Luiz Sousa:** mas vale repassar e entender se é isso mesmo que o que o Aurélio eh tá pensando, tá? Já aconteceu de ter desinformação entre o Aurélio e outras pessoas e em contract, por exemplo, a gente começou a implementar alterações lá olhando paraa Lap e aí o Aurélio falou: "Não, isso não é para fazer agora". Então acho que vale dar uma passadinha com Aurélio sobre esses esse tema. Eh, e o outro de olhar na lap também me parece estranho. O componente de de tela ter que olhar na lap para saber as coisas, né? Eu acho que ele, não sei se fica uma dependência, sei lá, quase cíclica aí, né? Que o chamador já olha a lápí o componente vem e olha a lap também. E me parece estranho.

  
  

### 00:22:25

  

**Gustavo Akira Uekita:** A gente fica

**Henrique Luiz Sousa:** É, me parece estranho também.

**Gustavo Akira Uekita:** sim.

**Henrique Luiz Sousa:** Então bate com ele esses dois pontos. Se se ele tiver disponível aí algum momento, você já faz isso. Senão eu vou puxar uma agenda com ele para para falar disso, tá?

**Gustavo Akira Uekita:** Beleza.

**Henrique Luiz Sousa:** Se ele falar que a gente vai ter que fazer isso, vai ter que fazer isso mesmo, a minha proposta é que a gente mantenha as customizações que a gente já fez e que a gente crie algum um service, alguma coisa que entende quem tá chamando e aplica essas configurações já para para eles, né, deixando isolado e permitindo que que outros que forem usar possam customizar se quiser.

**Luiz Morais:** Exatamente.

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** A princípio é essa essa impressão que passa, gente, que todas essas coisas que você falou, eu acho que vale a gente dar uma olhada, porque, por exemplo, a LAP ela pega pelo costume journey web e, por exemplo, ele só recebe a LAP. Aí ele vai lá,

**Henrique Luiz Sousa:** Угуm.

**Luiz Morais:** faz uma busca ele mesmo e, por exemplo, pega o ID da biometria, passa pro nosso ID, o ID da biometria. Nosso ID não precisa lidar com isso.

  
  

### 00:23:24

  

**Henrique Luiz Sousa:** Угу.

**Gustavo Akira Uekita:** de

**Luiz Morais:** De repente pode ser nesse nessa camada que acontece essas coisas aí.

**Henrique Luiz Sousa:** Угу.

**Luiz Morais:** E eu acho que vale a gente fazer a análise por causa disso. Se for, aí parece que algo até melhor,

**Henrique Luiz Sousa:** Uhum.

**Luiz Morais:** mas se não for, realmente é eh eh fica ruim mesmo eh com essa limitação.

**Henrique Luiz Sousa:** Uhum. Eh,

**Gustavo Akira Uekita:** Uhum.

**Luiz Morais:** Vale só fazer essa análise.

**Henrique Luiz Sousa:** hum. Antes da gente parar para analisar, eu acho que vale a gente conversar com o Aurélio e entender primeiro pra gente não parar o que tá em

**Luiz Morais:** Hum.

**Gustavo Akira Uekita:** Conversar com Aurélio.

**Luiz Morais:** Tá bom.

**Henrique Luiz Sousa:** andamento, não perder tempo e e seguir,

**Luiz Morais:** Uhum.

**Gustavo Akira Uekita:** Sim,

**Henrique Luiz Sousa:** né? Boa,

**Gustavo Akira Uekita:** faz sentido. Eu vou tentar falar com Aurel.

**Henrique Luiz Sousa:** boa.

**Gustavo Akira Uekita:** Se ele tiver um tempinho, aí eu já falo com ele. Aí eu venho trazendo notícias.

**Henrique Luiz Sousa:** É boa.

**Gustavo Akira Uekita:** Fechou,

**Henrique Luiz Sousa:** Beleza.

**Gustavo Akira Uekita:** pessoal.

**Luiz Morais:** Beleza,

**Henrique Luiz Sousa:** Fechado.

**Luiz Morais:** fechou.

**Gustavo Akira Uekita:** Obrigado, pessoal. Um bom almoço e um bom trabalho.

**Henrique Luiz Sousa:** Valeu,

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Até mais,

**Luiz Morais:** pessoal.

**Henrique Luiz Sousa:** gente.

**Gustavo Akira Uekita:** pessoal.

**Luiz Morais:** Bom dia.

**Thiago Lobo Da Silva:** Valeu,

**Henrique Luiz Sousa:** Bom dia.

**Gustavo Akira Uekita:** Bom dia,

**Henrique Luiz Sousa:** C

  
  

### A transcrição foi encerrada após 00:24:31

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
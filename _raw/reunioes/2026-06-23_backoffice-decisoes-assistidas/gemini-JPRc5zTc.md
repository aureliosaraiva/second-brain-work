# ð Observações  

 jun. 23, 2026

## Backoffice - Decisões Assistidas

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Gustavo Bertolino](mailto:gustavo.bertolino@creditas.com) [Thiago Kido](mailto:thiago.kido@creditas.com.br) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br)

Anexos [Backoffice - Decisões Assistidas](https://calendar.google.com/calendar/event?eid=NWxkaGNrNDU4YmprbDk1aHJpcmN0am42NmQgaGVucmlxdWUuc291c2FAY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?usp=drive_web&tab=t.t4kicj97ivyw) 

  
  

### Resumo

Reunião de alinhamento técnico sobre arquitetura de vistoria, fluxos de decisão assistida e estratégias de implementação modular.  
  
**Arquitetura e Integração Técnica**  
O componente de vistoria utiliza abstração via BFF, priorizando GraphQL para comunicação interna e HTTP para serviços externos. Decidiu-se manter o uso de GraphQL internamente no BFF para proteger dados sensíveis.  
  
**Estrutura de Decisão Assistida**  
Implementou-se um modelo modular que permite adicionar novas tarefas via configurações, evitando acoplamento desnecessário. A estratégia centraliza motivos de decisão e estados Grayzone na L\_A\_P para automatizar o processamento.  
  
**Entrega Faseada e MVP**  
Priorizou-se o reaproveitamento de componentes existentes para cumprir os prazos do trimestre. A equipe focará na entrega do fluxo crítico de vistoria antes de implementar funcionalidades complexas de refluxo.

  
  

### Próximas etapas

  - \[Gustavo Bertolino\] Refatorar pacote decisão: Remover a lógica específica de vistoria do pacote genérico de decisão assistida. Manter o componente abstrato para permitir a integração de novos contextos.
  - \[O grupo\] Alinhar com orquestração: Conversar com o time de orquestração para alinhar a implementação da criação de tarefas de backoffice baseada em resultados de política Grey Zone. Garantir que o gatilho de status esteja configurado corretamente para exibir a tarefa no gerenciador de atividades.
  - \[Luiz Morais\] Coordenar front-end: Alinhar com Mateus Alcova a divisão de trabalho para a construção das telas de backoffice.
  - \[A equipe\] Planejar fluxos: Desenhar o fluxo de decisões assistidas e documentar os pontos de integração com o orquestrador. Definir as etapas de gatilho de tarefas e o comportamento apos decisao.

  
  

### Detalhes

  - **Objetivo da Reunião**: Henrique Luiz Sousa iniciou a reunião com o intuito de promover uma troca de experiências técnica entre os times sobre o desenvolvimento do componente de vistoria no backoffice. O objetivo central foi alinhar as práticas utilizadas no componente de vistoria existente para futuras implementações, como comprovante de renda, residência, biometria e documentoscopia ([00:02:40](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.1xzkvzdiav1v)).
  - **Visão Geral do Componente de Decisão Assistida**: Gustavo Bertolino apresentou a estrutura do "Gerenciador de Atividades" e o componente de "Decisão Assistida", destacando a reutilização de elementos implementados pela equipe do CJ Tools. O sistema permite que analistas visualizem tarefas, utilizem filtros para segmentação e tomem decisões, como aprovar, reprovar ou pendenciar, que são persistidas em sub-recursos da LAP ([00:05:15](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.2pke5mzagg0w)) ([00:19:36](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.c48i2xeo5uns)).
  - **Arquitetura Técnica e Integração com BFF**: Gustavo Bertolino explicou que o componente de vistoria utiliza uma abstração via BFF para se comunicar com o serviço de inspection e obter dados específicos de vistoria ([00:09:30](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.tuix8iq2n40)). Ficou claro que o backoffice opera de forma independente, sem replicar as ações diretamente para parceiros externos ou outros fluxos fora do controle do backoffice ([00:10:27](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.uj378dg2fjzo)).
  - **Protocolos de Comunicação (GraphQL e HTTP)**: Mateus Alcova e Gustavo Bertolino discutiram a escolha entre GraphQL e HTTP para integrações internas e externas ([00:13:48](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.gk07tm6bfpxq)). Foi esclarecido que o GraphQL é utilizado para compor dados de múltiplas fontes de forma eficiente, enquanto chamadas HTTP são preferidas para integrações com serviços externos, mantendo a propagação do contexto de segurança do usuário ([00:16:00](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.e88ueb7cogoh)).
  - **Depreciação de GraphQL no Frontend**: Houve uma discussão sobre a diretriz técnica de deprecamento do uso de GraphQL no front-end, sendo substituído por chamadas HTTP. No entanto, o uso de GraphQL permanece aceito e recomendado para chamadas internas entre plataformas no âmbito do BFF, garantindo que informações sensíveis não sejam expostas publicamente em chamadas externas ([00:18:45](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.dexp5nr3iak5)).
  - **Organização de Código e Abstração**: Gustavo Bertolino demonstrou como a estrutura de código permite a criação de novas abas através de um mapa de configurações, evitando a necessidade de modificar o componente central de decisão assistida para cada novo tipo de tarefa. A estratégia visa manter o componente de vistoria isolado em seu próprio pacote, garantindo a reusabilidade e evitando acoplamento desnecessário ([00:21:05](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.41aux1jinhki)) ([00:39:45](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.3wyt8rx5lo3e)).
  - **Persistência de Dados e Lógica de Motivos**: Foi detalhado que as decisões tomadas pelos analistas, incluindo o motivo da decisão, são persistidas em objetos aninhados de sub-recursos na LAP. O time está definindo uma estrutura normalizada para os motivos, visando centralizar essas informações na LAP para que possam ser utilizadas em diferentes tipos de atividade, como vistoria e, futuramente, documentoscopia ([00:25:30](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.s7fdm6b9q11b)).
  - **Integração com Orquestração e Grayzone**: Guilherme Malinski e Gustavo Bertolino discutiram como o sistema deve reagir a resultados de políticas do tipo "Grayzone" ([00:27:50](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.8zo26a70hn4)). O fluxo ideal envolve o orquestrador identificando esse status e criando automaticamente uma tarefa com status "created" no sub-recurso de análise, permitindo que a tarefa apareça no gerenciador de atividades para ser atribuída e processada pelo analista ([00:29:45](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.92sbf5ubdsw1)).
  - **Fluxo de Decisão e Refluxo**: Gustavo Bertolino esclareceu que os botões de ação atualizam a tarefa no backend com motivos específicos. Esses motivos permitem que o orquestrador diferencie casos retentáveis, como pendências que permitem refluxo, de rejeições definitivas, otimizando o processamento automático após a decisão do analista ([00:32:49](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.jn66d7j5zicm)).
  - **Melhorias na Interface e Notas**: Foi abordada a necessidade de campos de comentários distintos para o analista (mensagem visível) e para anotações internas (mensagens internas), conforme solicitado pelo design. Esta estrutura já está sendo implementada para vistoria e servirá de modelo para outros componentes, incluindo o histórico de decisões no visualizador de LAP ([00:36:12](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.1ag9n22dhbnw)).
  - **Estratégia de Implementação e MVP**: Ronaldo Dias reforçou a importância de reaproveitar ao máximo os componentes existentes para atender aos prazos do trimestre. O foco é uma entrega de valor faseada, priorizando o funcionamento do fluxo crítico de vistoria, aceitando que nem todas as funcionalidades complexas de refluxo estejam prontas inicialmente ([00:41:11](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.pr69jei11zdc)).
  - **Próximos Passos e Colaboração**: Luiz Morais concluiu que o fluxo de ponta a ponta está compreendido, restando a documentação e o início da implementação técnica ([00:44:00](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.hud8zjbzf43i)) ([00:51:25](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.td8v39ivqse)). Henrique Luiz Sousa sugeriu que a equipe entre em contato com Mateus Alcova para auxiliar na construção das telas e alinhar a divisão das tarefas, garantindo que o planejamento seja executado sem retrabalho ([00:51:25](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.td8v39ivqse)) ([00:54:33](https://docs.google.com/document/d/15bjUA8IhlHF8fY7VHsXh_t4Olt0esVT6aAhJPRc5zTc/edit?ouid=108913238464406425154#heading=h.2uj4vbc2vy4q)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=1sUYBef6zt0BakTVaFtBDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 jun. 23, 2026

## Backoffice - Decisões Assistidas - Transcrição

### 00:00:22

  

**Gustavo Akira Uekita:** Band.

**Luiz Morais:** Bom dia, Keira. Beleza,

**Gustavo Akira Uekita:** Beleza. Bom dia, Thaago.

**Thiago Lobo Da Silva:** Bom dia.

**Gustavo Akira Uekita:** Beleza.

**Luiz Morais:** é hoje que tem o jogo do Brasil. É.

**Gustavo Akira Uekita:** Não, amanhã.

**Thiago Lobo Da Silva:** Beleza.

**Luiz Morais:** N em São Paulo,

**Gustavo Akira Uekita:** Manhã Brasil será.

**Luiz Morais:** pessoal não tem esse feriado de São João não, né? Aqui é feriado,

**Gustavo Akira Uekita:** Caraca,

**Luiz Morais:** pessoal. Para tudo aqui.

**Gustavo Akira Uekita:** aqui

**Luiz Morais:** Esposa tá até minha esposa tá aqui.

**Gustavo Akira Uekita:** não.

**Luiz Morais:** De noite, que que a gente vai fazer de noite?

**Thiago Kido:** Bom dia,

**Gustavo Akira Uekita:** Bom dia. Tchau.

**Thiago Lobo Da Silva:** Bom

**Luiz Morais:** Bom

**Gustavo Akira Uekita:** Bom dia,

**Thiago Kido:** gente.

**Gustavo Akira Uekita:** Kid.

**Luiz Morais:** dia.

**Thiago Kido:** Tudo bem com

**Thiago Lobo Da Silva:** dia,

**Gustavo Akira Uekita:** É.

**Thiago Kido:** vocês?

**Luiz Morais:** O ja.

**Gustavo Akira Uekita:** Depende, bem, depende o que que é bem aquela.

  
  

### 00:01:22

  

**Thiago Kido:** Todo mundo sofrendo com esses componentes aí, né, velho?

**Gustavo Akira Uekita:** Nossa senhora ontem, ontem eu tavaando junto com o Vinícius. Putz, grila cara, acho que eu, eu acho que eu saí do PC era umas 9 da noite.

**Thiago Kido:** Tá doido.

**Gustavo Akira Uekita:** Nossa senhora.

**Thiago Kido:** M.

**Gustavo Akira Uekita:** Eu a porque local tá funcionando tudo, batendo local batendo stage tá funcionando, as coisas estão funcionando, só não tá funcionando navegação. Então acho que alguma coisa quando eles estão fazendo base name lá em no vou conversar com ele hoje. esse negócio de comprovante, esse negócio de componente novo, arquitetura não

**Luiz Morais:** Já já colocaram no fluxo li de forma.

**Gustavo Akira Uekita:** já

**Luiz Morais:** Que bom que aqui no cofre, pelo que eu vi, isso vai depender disso.

**Gustavo Akira Uekita:** é eh eu acho, é justamente isso, eu acho que tá dando problema, que a rota, né, eles colocaram como barra lap, né, comprovante renda barra lap. Então eu acho que não tá. Quando ele vai pra barra lap/ra upload, ele vai, ele trava, né? Que aí ele desmonta o negócio agora.

**Thiago Lobo Da Silva:** Угуm.

  
  

### 00:02:40

  

**Henrique Luiz Sousa:** E aí, bom dia, Ja.

**Mateus Alcova:** E aí, pessoal?

**Gustavo Akira Uekita:** Vo.

**Mateus Alcova:** Буде

**Luiz Morais:** Pelo que eu vi,

**Thiago Kido:** B

**Luiz Morais:** o fluxo tem que para gerar o dado tem que vir pelo lead form até, por exemplo, endereço, até chegar no ID de residência vai gerar. Aí a gente entra pelo portal de operações, vai naquela gerenciador de atividades e consulta por lá, né? Para alterar tem aquela modalzinha de aprovar. Aí eu vi até alguns end points aqui que eu ela lei que ela bate aí confirmar com vocês.

**Gustavo Bertolino:** Bom dia, pessoal.

**Henrique Luiz Sousa:** Bom dia.

**Luiz Morais:** Поче Ja.

**Gustavo Akira Uekita:** Ja.

**Henrique Luiz Sousa:** Eh, o Gustavo, Gustavo já chegou por aqui, então acho que a gente pode ir começando também. Eh, gente, bom dia para todos. Eh, eu marquei esse papo com você, Quido, e você, Gustavo, eh, pra gente fazer uma troca de experiência mesmo, né? vocês estão desenvolvendo lá o componente de vistoria, né, no backoffice. E a gente vai começar a a a desenvolver também o nosso componente, né, de comprovante de renda de de residência primeiro, depois renda, eh biometria, documentoscopia.

  
  

### 00:04:00

  

**Henrique Luiz Sousa:** Então, eh, acho que é válido a gente fazer uma troca de experiências, né? Já, eh, entender um pouquinho o que que você, como que vocês estão fazendo. E aí vai ser legal se vocês puderem mostrar também um pouco como como é e aí já aproveitar também pro pro pessoal tirar dúvidas, né? Eh, bom, mas beleza. Aí, se vocês quiserem puxar aí, Gustavo ou Quido, fiquem a

**Thiago Kido:** Acho que é mais o Gustavo,

**Henrique Luiz Sousa:** vontade.

**Thiago Kido:** né? Vocês querem mais saber do decisões assistidas,

**Thiago Lobo Da Silva:** S.

**Thiago Kido:** né?

**Gustavo Bertolino:** É,

**Thiago Kido:** É ele que tá mais na frente disso aí.

**Gustavo Bertolino:** é, eu vou apresentar o que eu puxei aqui de desenvolvimento aqui no backoffice.

**Henrique Luiz Sousa:** Isso.

**Gustavo Bertolino:** Então, tem bastante coisa para que já pode ser reutilizada porque CJ CJ Tools já implementou. Então, se vocês precisam de um de uma implementação para centralizar as tarefas de um analista que vai cuidar da parte de documentoscopia, etc., esse seria basicamente o caminho, né? Dentro aqui do portal, a gente tem essa parte de gerenciador de atividades.

  
  

### 00:05:15

  

**Gustavo Bertolino:** E aqui a gente tem as atividades que qualquer analista ali vai ter visibilidade, tá? Eh, só para só um disclaimer, teve também coisas feitas por Autofim, mas eles fizeram em outra em outro em outra tela. Então, não, as coisas de autofim não tá não estão sendo trazidas nessa listagem de atividades. Deixa eu mostrar aqui a listagem porque o essa parte de decisão assistida começa por aqui, né? Então aqui já tem uma listagem também feita por CJ Tools, em que você tem as tarefas aqui aparecendo para eh pros analistas. E aí tem várias segmentações aqui, desde produto até o tipo de atividade, o status e a própria LAP. Aqui você tem os filtros, são os campos aqui, e também tem a própria busca pela LAP. Eh, quando você faz uma busca aqui, por exemplo, deixa eu pegar aqui um uma atividade, você pode tanto manipular essa listagem para ela aparecer aqui já de acordo com o status, mas você também tem você tem a possibilidade de buscar pelo pela própria LAP. Aí você vai ter uma uma ou mais atividades atrelada a essa Lap, né? Então, vou pegar aqui um exemplo da tarefa que eu tava olhando ali. Então, basicamente, essa tela aqui, eh, boa parte dela eu fiz reaproveitando que já tem dentro lá de decisão assistida, de que o pessoal de CJ Tools implementou.

  
  

### 00:06:55

  

**Gustavo Bertolino:** E aí essa esse painel aqui, esse card em específico de vistoria aí eu eu que implementei. E aí reaproveitando também esses botões que já tem implementado lá pro com eh em outro no próprio componente de de decisão assistida. Eh, então esse esse botão ele ele chama um modal que é para decidir eh para fazer pro analista tomar a decisão dele e persistir. Vou mostrar isso também num num subrecurso lá da Lap chamado análises.

**Thiago Kido:** e

**Gustavo Bertolino:** Então tudo que é feito aqui em termos de aprovar, reprovar ou pendenciar, vai persistir eh essa essa análise, né? Eh, essa essa decisão vai ser persistida lá nesse subrecurso da Lap que o pessoal criou recentemente. Esse painel de notas, ele também já tá implementado nessa tela. Então, essa tela aqui mais de toda essa parte aqui é meio que genérico, né? O pessoal de CG do Dol já implementou. Então, por exemplo, eu vou mudando só as abas aqui, né? Mas esse esqueleto aqui com as informações da Lapas aqui, eh, por enquanto tá implementado de maneira genérica para todo tipo de tarefa. Ã, mas caso a pessoa que o o time queira customizar também é possível, tá?

  
  

### 00:08:19

  

**Gustavo Bertolino:** Isso aqui também é um painel que, tipo, tá ali persistindo os dados aqui de notas do analista e é persistido num outro subrecurso chamado notes lá de da LAP também. Eu vou mostrar aqui. É, até aí o entendimento tá tá OK assim da parte mais visual assim, tipo, é isso que vocês precisam? É,

**Henrique Luiz Sousa:** É essa ideia que

**Gustavo Bertolino:** a importante, é importante a gente ter o alinhamento assim de que do que vocês querem,

**Henrique Luiz Sousa:** é

**Gustavo Bertolino:** né? Porque se não for isso aí a gente não tá falando mesma

**Henrique Luiz Sousa:** boa.

**Gustavo Bertolino:** língua.

**Henrique Luiz Sousa:** É, é isso que a gente precisa. Sim. Ô, ô, Gustavo, eh, pelo que nós mapeamos, nós vamos adicionar algumas abas aí nessa nessa mesma tela, né? Então, eh, é exatamente o que a gente tá planejando. Aí eu queria,

**Gustavo Bertolino:** Você

**Henrique Luiz Sousa:** eu, eu já fiquei com algumas dúvidas que eu queria aproveitar. Eh, quando a gente adiciona um registro ali, eh, esse registro ele vem ele vem através de um listener da política. Eh, você bate em algum lugar para obtê-lo, como que você faz?

  
  

### 00:09:30

  

**Gustavo Bertolino:** fala para aparecer esse notes aqui.

**Henrique Luiz Sousa:** Não, no vistoria ali, ó. Vistoria C4.

**Gustavo Bertolino:** Ah, isso aqui é aí eu não,

**Ronaldo Dias:** para criar uma

**Luiz Morais:** Vem do L forme, né?

**Gustavo Bertolino:** isso aqui,

**Ronaldo Dias:** tarefa.

**Gustavo Bertolino:** isso aqui é um é uma informação que a gente obtém lá de inspection via BFF.

**Henrique Luiz Sousa:** Isso.

**Gustavo Bertolino:** Então, BFF tem a abstração dele eh para bater em inspection e popular, alimentar esse cardzinho aqui só, porque isso aqui é específico de vistoria. Isso aqui, isso aqui não é da Lap, tá? Então esse cardzinho aqui,

**Henrique Luiz Sousa:** Tá.

**Gustavo Bertolino:** como eu falei, aí eu tive que implementar porque isso aqui é de fato algo específico da vistoria, né? Então, por trás dos panos,

**Henrique Luiz Sousa:** M.

**Guilherme Malinski:** daí.

**Gustavo Bertolino:** a gente tem eh métodos lá de BFF dentro aqui do backoffice, mas dentro de um do pacote ali de inspection, né? só para não ficar espalhado pelo pelos outros componentes. Então, a gente tem um pacote de inspection e lá dentro tem os métodos,

**Guilherme Malinski:** M.

**Gustavo Bertolino:** as abstrações de gate e de BFF para bater lá inspection de fato, pegar as informações aqui.

  
  

### 00:10:27

  

**Gustavo Bertolino:** Não tá populado tudo inclusive, tá? Porque a gente tá desenvolvendo isso, Kido tá puxando mais essa parte de popular aqui com o link do Laudo, com o link do próprio parceiro, né, para pro analista, a partir de um link aqui, ele pular lá paraa experiência do parceiro e fazer a análise lá. Então isso é importante também eh frisar, tá? Aqui tudo que é feito aqui é só para o backoffice. Ele não vai replicar nada para parceiro, para para autovich ou se vocês têm aí a parte de documentoscopia. Eh, essa parte aqui é só para persistir e popular informações sobre o backoffice. Então, a tarefa da analista vai ser persistida aqui e aí não tem nada que não tem nada a ver com o que vai o que o que rola por fora, né? Então, tipo, ele faz a vistoria dele por fora lá na Autovist.

**Henrique Luiz Sousa:** Угу.

**Gustavo Bertolino:** Ah, beleza. Fez a vistoria, tá tudo OK. Ele volta aqui e persiste a sua decisão. Então aqui é basicamente uma persistência, um centralizador de decisões. Tudo que ele faz por fora, o backfice não enxerga, tá?

  
  

### 00:11:29

  

**Gustavo Bertolino:** Isso é isso é para deixar bem claro, porque às vezes a pessoa acha que, ah, eu coloquei aqui o penciar e pendenciei, ah, e não replicou lá no na no parceiro, que aconteceu? Não, tipo, não é para replicar mesmo. Então, são coisas separadas,

**Henrique Luiz Sousa:** Boa.

**Gustavo Bertolino:** né?

**Henrique Luiz Sousa:** Uhum. Eh, no nosso caso, a gente vai eh inclui um registro nessa tela quando a gente tiver um greyzone, né, um retorno da política. Então, eh, foi por isso que eu perguntei o o a origem desse registro, né? Mas beleza,

**Gustavo Bertolino:** Uhum.

**Henrique Luiz Sousa:** acho que o nosso caso vai ser um pouco diferente.

**Gustavo Bertolino:** É, e inclusive os status aqui de cima, ó, por exemplo, esse status aqui e esse aqui são aí já são de coisas referentes a lap. Então, por exemplo, a gente até alinhou lá com o pessoal da operação que dizendo, ó, esse status aqui, ele vem da autovist, pessoal. Então, nem sempre vai casar com quem tá vindo aqui, porque aqui é mais referente ao que tá eh persistido e gravado lá lá na Lap, né? Então, tudo que é referente a essa parte mais genérica aqui,

  
  

### 00:12:27

  

**Luiz Morais:** Eu

**Gustavo Bertolino:** nem sempre vai casar com o que você tem de específico aqui, que às vezes depende lá de uma integração eh com parceiro ou alguma API externa, tá? Pode falar.

**Luiz Morais:** tenho umas perguntas, o Guilherme levantou a mão. É sobre essa, a minha pergunta é sobre esse, esse ponto mesmo, Gui, tu vai se perguntar sobre esse.

**Guilherme Malinski:** Pode falar, Luiz. Yeah.

**Luiz Morais:** Pronto, bem sobre esse ponto. a parte visual, eu tinha até visto eh bastante ontem, eh mas você até trouxe mais alguns aspectos aqui interessantes. Agora sobre essa esse fluxo já de integração, eh, OK, você falou que a parte de cima já vem da lap, eu tinha visto ontem também. Essa parte aqui do meio você falou que bate no BFF. Esse BFF ele falou que bate lá no inspection. Eh, esse BFF ele depois ele vai para um serviço de vocês ou é um serviço também aí do do que eu vi que ele usa um graphic também ou ele encaminha pro grafic e do graphic tem que ir pro para outro serviço externo para fazer algum tipo de consulta ou não. essa parte aí a gente pode fazer conforme o melhor caminho ou você sabe se existe alguma algum padrão arquitetural, mas nessa forma de integrar aí o o esse componente do miolo, BFF, grapel, serviços que consultam é de vocês,

  
  

### 00:13:48

  

**Gustavo Bertolino:** É, esse serviço de inspection é um serviço nosso, então ele ele centraliza integrações com os parceiros de vistoria.

**Luiz Morais:** né? Hum.

**Gustavo Bertolino:** Mas se vocês isso,

**Luiz Morais:** Bate no BFF do BFF chama esse serviço de vocês, né?

**Gustavo Bertolino:** agora se vocês querem criar uma camada, uma abstração de BFF que bata diretamente em alguma API externa,

**Luiz Morais:** Oh.

**Gustavo Bertolino:** eu acho que não tem problema. Aí é a decisão de vocês. Mas o BFF ele precisa ter a maneira dele de de de conversar com o mundo externo, né? Então, tipo, ele tem ali a camada de graphical,

**Luiz Morais:** Eu

**Gustavo Bertolino:** eu não sei se isso se é transformado em em http, tem um tem todo um esquema que o até o o Mateus Alcoa pode explicar melhor, que eu não sei como que funciona para essas integrações, né? Se tem um uma query graphical que é transformada em HTTP para depois

**Luiz Morais:** vi que alguns têm aqui.

**Gustavo Bertolino:** chamar o sei se tem algum esquema assim,

**Luiz Morais:** Gostaria até de

**Gustavo Bertolino:** tá?

**Mateus Alcova:** Então, pessoal, eh, basicamente o plataformel, ele tem o nome, eh,

**Luiz Morais:** entender.

**Mateus Alcova:** plataformado a gente ter um grafikel paraas nossas plataformas internas.

  
  

### 00:14:52

  

**Mateus Alcova:** Então, tudo que for externo, fora creditas, a gente pode usar o Rash mesmo, que é o nosso HTTP client. do Critas Lab mesmo,

**Gustavo Bertolino:** M.

**Mateus Alcova:** tá? Então ele tem os dois. Eh, então tudo que você que vocês veem como grafic é é uma forma da gente requisitar as nossas plataformas internas, porque é aquilo, né? A gente quer fazer sempre uma consulta que precisa de dados de person, precisa de dados de da LAAP e aí o Graphel resolve isso, né? Em uma única carry a gente consegue selecionar os dois e trazer essa informação, né? Pro BFF isso é perfeito, né? Eh, e aí é exatamente isso aí, ó. Eh, o HTCP client ele

**Luiz Morais:** Mas é um padrão, eh,

**Mateus Alcova:** consegue

**Luiz Morais:** é tipo determinístico. Aí tudo tem que passar pelo graf ou não pode escolher a depender da situação.

**Mateus Alcova:** seria ideal tudo se é um padrão, Luiz, tudo que é o front end ali, no caso, o backoffice, o a app dele, né, o front end, eh, ela tem que requisitar o BFF dessa aplicação. E aí o BFF dessa aplicação que que lida com outras coisas.

  
  

### 00:16:00

  

**Henrique Luiz Sousa:** Boa noite,

**Mateus Alcova:** A única exceção é no lado do do cliente aqui do nosso lado, por exemplo, em customer journey, por exemplo, eh, no web aqui, que é a gente requisita direto no widget de OTP, né? a gente requisita direto o ALF,

**Henrique Luiz Sousa:** o

**Mateus Alcova:** porque não precisa passar pro BFF por questões de tudo ali que foi construído.

**Luiz Morais:** Não, BFF, tranquilo. Eu falo assim,

**Gustavo Bertolino:** Não, a questão

**Luiz Morais:** OK, o pronte aí tem que isso, tem que chamar esse BFF,

**Gustavo Bertolino:** Ah.

**Luiz Morais:** mas do BFF você vai para outro serviço interno, como você falou, o grafico já é utilizado. Isso essa parte de ir para outro serviço interno via graphicl, ela todos tm que ser assim ou não? depender do tipo de consulta, o tipo de desafio, porque às vezes o graf composição, ele fica com a performance mais ruim, aí a gente teria, tem que às vezes que escolher outra maneira. Tem sempre que ser pelo graf, depois de tá no BFF já e vai para um serviço interno, por exemplo, Trust, a gente vai consultar alguma coisa em Trust, tem que ser via ou não?

**Gustavo Bertolino:** É,

**Luiz Morais:** Pode ser

**Gustavo Bertolino:** me ó,

**Mateus Alcova:** Uhum.

  
  

### 00:16:56

  

**Gustavo Bertolino:** olhando o código aqui,

**Luiz Morais:** direto

**Gustavo Bertolino:** parece que tenho cham, eu tenho também a possibilidade de fazer chamadas HTTP diretamente.

**Luiz Morais:** HTP, né?

**Mateus Alcova:** He, é possível, é possível fazer também. Ele persiste o security contact também,

**Gustavo Bertolino:** Ó.

**Mateus Alcova:** ó. O importante é tá usando o HTTP client interno nosso ali,

**Luiz Morais:** Boa.

**Mateus Alcova:** ele propaga o security contact, né?

**Gustavo Bertolino:** Hum.

**Mateus Alcova:** Isso é muito bom porque o as informações e o initial user do usuário vão até o final, né? Eh, mas é isso, Luiz. O problema, Luiz, é quando você quer, você começa o Rash e aí você quer uma informação de LAAP, aí ferrou,

**Luiz Morais:** Mhm.

**Mateus Alcova:** você já vai ter que emendar uma outra request. Então tem prós e contras aí. Eu sempre gostei de colocar o grafel no meio,

**Luiz Morais:** Eh,

**Mateus Alcova:** eh, por conta disso.

**Luiz Morais:** é o pode facilitar bastante coisa, principalmente que o graf já deve ter algumas camadas prontas, né? Ah, exceto quando tem alguns desafios, muitas vezes de performance, às vezes a a composição ele fica mais muito mais lenta travando, já aconteceu comigo.

  
  

### 00:17:53

  

**Luiz Morais:** E às vezes foi o caso da gente não optar por gráfico fiel. Mas bom saber que tem essas duas

**Gustavo Bertolino:** É, e assim,

**Luiz Morais:** opções.

**Gustavo Bertolino:** se você precisa algum de alguma informação da LAP, eu acho que já tem abstrações aqui a nível de BFF também que você pode chamar no seu componente, sabe? Então eu acho que é legal ter essa flexibilidade justamente pelo user case que você trouxe,

**Luiz Morais:** Boa.

**Gustavo Bertolino:** Luiz. Às vezes eu eu tenho uma integração ali muito específica e a HTTP resolve para mim porque é uma informação ali, tipo,

**Luiz Morais:** É,

**Gustavo Bertolino:** eh, que eu não preciso.

**Luiz Morais:** e bem e bem rápido. Uma vez aqui no governo, a gente foi fazer uma consulta que tinha vários serviços diferentes, escolas, turmas, eh notas. E aí quando eu ia fazer o gráfico ficava muito mais lento do que com outras eh opções.

**Gustavo Bertolino:** Perfeito. Ah, então aqui eh acho que tá respondido, né? Dentro aqui do BFF, do backoffice, a gente tem a flexibilidade de usar ambos, tá? Ambos protocolos.

**Henrique Luiz Sousa:** Só só um ponto que eu que eu fiquei na dúvida. Eh, tem uma DR do Aurélio que fala que a gente tá deprecando a utilização do graphic, né?

  
  

### 00:18:45

  

**Luiz Morais:** Boa.

**Mateus Alcova:** Ah, sobre esse ponto, Henrique,

**Gustavo Bertolino:** M.

**Mateus Alcova:** eh, graphicl, o BFF utiliza grafic entre o app no front end,

**Henrique Luiz Sousa:** Então,

**Mateus Alcova:** você entendeu? Eh, não é o grafel entre plataformas somente ali no lado do BFF, sabe? Não sei se ficou claro. Eh, hoje a gente tem aplicações que o front end, o app ali mesmo,

**Henrique Luiz Sousa:** tá

**Mateus Alcova:** ele requisita uma carry eh eh graphel,

**Henrique Luiz Sousa:** Não.

**Mateus Alcova:** né? Desculpa. Tô inspiração tá zoada aqui.

**Luiz Morais:** O front chama graphic L.

**Mateus Alcova:** Eh,

**Luiz Morais:** Aí essa parte que o front que chama grafel que vai ser deprecated,

**Mateus Alcova:** exato. Vai, vai ser rash.

**Luiz Morais:** mas o BFF chama

**Mateus Alcova:** A

**Henrique Luiz Sousa:** Tá pro pro BFF ainda,

**Mateus Alcova:** ideia,

**Luiz Morais:** o

**Henrique Luiz Sousa:** eh, é aceito, é só fora do BFF que não.

**Mateus Alcova:** exatamente,

**Ronaldo Dias:** A gente pode usar em chamadas internas,

**Luiz Morais:** bom M.

**Mateus Alcova:** é são conceito.

**Ronaldo Dias:** não pode chamar numa chamada pública.

  
  

### 00:19:36

  

**Henrique Luiz Sousa:** Beleza.

**Gustavo Bertolino:** Ah.

**Ronaldo Dias:** Acho que você acaba expondo mais do que você poder deveria em alguns casos.

**Mateus Alcova:** Exatamente.

**Ronaldo Dias:** Acho que é mais uma questão de segurança aqui, tá?

**Mateus Alcova:** Mas não expor mesmo.

**Gustavo Bertolino:** Boa. Aí, como eu tava dizendo, né?

**Luiz Morais:** Вот.

**Gustavo Bertolino:** Aqui a gente tem os recursos da Lap, onde eh, como eu tava falando para vocês, onde são persistidos e gravados tudo que é feito lá no naquela eh tela de de análise de tarefa, tá, da decisão assistida. Então, eh, quando vocês olharem ali, né, por exemplo, os métodos aqui do decisão assistida, deixa eu pegar aqui. Então, dentro aqui desse componente, né, desse pacote decision review, é onde fica empacotado, centralizad as coisas aqui de de decisão assistida, tá? Então, por exemplo, desde os botões lá que eu tô que eu mostrei para você de eh para vocês de aprovação, deenciamento, de rejeição, e os modais eles estão todos aqui. Eh, e aí, tipo, deixa eu pegar aqui o o BFF.

**Mateus Alcova:** rapidinho. É, mas ali nas tabs, cara, tem alguma algum padrão de pasta separando por por o que é vistoria e tal ou você tipo tá tudo aí,

  
  

### 00:21:05

  

**Gustavo Bertolino:** Ó, isso

**Mateus Alcova:** os nomes dos arquivos tá tipo tá tá junto assim,

**Gustavo Bertolino:** aqui

**Luiz Morais:** О.

**Mateus Alcova:** não tem uma nenhuma separação pro contexto.

**Gustavo Bertolino:** tem, cara. Tipo, aqui eu coloquei vistoria, mas já vou arrancar daqui porque ele tem que morar lá em na parte de um pacote de inspection. Aqui tem que ser só uma só uma casca mesmo do tipo quando eu tenho quando eu tenho

**Mateus Alcova:** Ah, tá, entendi

**Gustavo Bertolino:** uma uma tab,

**Mateus Alcova:** agora.

**Gustavo Bertolino:** eu tenho uma espécie de de mapa aqui, ó, onde eu tenho o as diferentes tabs que eu quero criar. Eh, e aí só esse, só esse arquivo, só só essa só esse componente que tesque tab definitions, que vai conhecer as tabs de fato que vão ser que vão ser criadas. Mas o componente, tipo, o o painel, né, o card em si, ele tem, eu eu tô colocando ele lá em inspection porque ele é específico de de vistoria e e decisão assistida, ele tem que conhecer só uma interface, só um um contrato mesmo, né?

**Mateus Alcova:** Entendi.

**Gustavo Bertolino:** Por isso que eu tô tipo meio que sepando. E aí, ô ô, Mateus, eu tenho até esse tab config aqui, ó, que ele tem esse mapa, tá vendo, ó?

  
  

### 00:22:14

  

**Gustavo Bertolino:** Então, por esse mapa, ele vai se orientando o par o aquela aquele esqueleto de decisão ele vai ele se orienta para ou montar uma tab, um conjunto de tabs default, ou ele monta um conjunto de tab que tem aqui especificado para ele. No caso, já passei vistoria. Então é só é só é só nesse arquivo que ele vai conhecer alguma coisa referente à documentoscopia ou eh ou vistoria e etc. Porque esse esse esse componente em si aqui, ó, eh ó, esse ele vai ele vai chamar esse painel aqui e esse painel ele tá lá, eu eu já eu já coloquei ele lá em inspection, tá? Então, a ideia é que isso aqui fique o mais abstrato possível para que eu não para que as coisas não colidam aqui, né? Do tipo isso aqui passar o esse componente aqui de decisão assistida, começar a conhecer muitas coisas de vistoria ou de documentoscopia. A ideia não é essa, tá? A ideia é que tudo que é referente a esses a esses escopos fique no componente respectivo a ele. Então aqui eu tô ainda implementando, então talvez tenha uma vazou algum contexto aqui. Eu tô eh colocando coisas de vistoria, por exemplo, aqui dentro dentro desse desse pacote, desse componente de decisão assistida.

  
  

### 00:23:33

  

**Gustavo Bertolino:** Mas a ideia é que eu a ideia é que na minha implementação que já remova para ele conhecer o menos possível, tá?

**Henrique Luiz Sousa:** Ô Gustavo, então vocês estão salvando na aplicação de vocês o o os registros que vão que são exibidos aí?

**Gustavo Bertolino:** É o que é referente a essa parte que para popular essa parte a gente salva. É tudo é referente lá de de inspection, da aplicação específica nossa,

**Henrique Luiz Sousa:** Tá.

**Gustavo Bertolino:** mas a decisão em si,

**Henrique Luiz Sousa:** Uhum.

**Gustavo Bertolino:** pendenciar, reprovar, etc. Isso é um recurso da LAP.

**Henrique Luiz Sousa:** Hum.

**Gustavo Bertolino:** Então tudo que é feito aqui é mais genérico. Aí tipo quando o cara vem aqui,

**Henrique Luiz Sousa:** Tá.

**Gustavo Bertolino:** escolhe o motivo, que ainda vai também ter um recurso lá da Lap para uma lista de motivos específicos aqui para para essa parte de vistoria.

**Henrique Luiz Sousa:** Uhum.

**Gustavo Bertolino:** Aí pode evoluir para outras para outros tipos de de atividade, né? Documentoscopia e etc. Mas,

**Henrique Luiz Sousa:** Mhm.

**Gustavo Bertolino:** por exemplo, aqui vai ter uma lista de motivos também que vão que uma lista específica que vai morar lá na Lap.

**Henrique Luiz Sousa:** Você

  
  

### 00:24:33

  

**Luiz Morais:** Esses motivos vêm de do serviço de vocês? É é particular, digamos assim, ou tem um

**Gustavo Bertolino:** É tipo,

**Luiz Morais:** lugar?

**Gustavo Bertolino:** pessoal de produto vai estabelecer a lista de motivos, mas o os motivos em si eles vão morar na LAP para ficar tipo centralizado lá,

**Henrique Luiz Sousa:** tá filtrando aí por produto,

**Gustavo Bertolino:** tá?

**Henrique Luiz Sousa:** pegando os motivos, filtrando pelo produto que você tá tá usando.

**Gustavo Bertolino:** Não, aqui, tipo, eu tô só pegando os motivos e isso aqui tá mocado ainda, porque a gente não decidiu como vai ser a estrutura.

**Henrique Luiz Sousa:** Ah,

**Luiz Morais:** Ah,

**Henrique Luiz Sousa:** tá,

**Luiz Morais:** isso que eu ia perguntar, de onde vinha os motivos.

**Henrique Luiz Sousa:** tá.

**Gustavo Bertolino:** Isso é

**Henrique Luiz Sousa:** Ô, ô, Ronaldo, aí acho que o Ronaldo pode ajudar.

**Gustavo Bertolino:** aí

**Henrique Luiz Sousa:** O pessoal de de orquestração ia desenvolver isso lá do lado deles na LAP, não é?

**Ronaldo Dias:** Isso tá no tá no spike lá,

**Gustavo Bertolino:** a gente é a gente tá estudando

**Ronaldo Dias:** mas o gast tá tá bem por dentro

**Henrique Luiz Sousa:** Ah\! Ah\!

**Ronaldo Dias:** também.

**Henrique Luiz Sousa:** Boa\!

**Gustavo Bertolino:** justamente como vão qual vai ser essa listagem de motivos aí, se vai ser segmentada por produto agora ou eh depois quando a gente for vendo as segmentações serem necessárias.

  
  

### 00:25:30

  

**Gustavo Bertolino:** Mas a gente tá estudando justamente a estrutura dessa lista de motivos e como que ela vai morar lá na LAT, né? Porque a gente tem que alinhar bem como que vai ser essa estrutura, porque tem uma amarração aqui, né, do tipo, eh, deixa eu pegar aqui o recurso análises. Então, por exemplo, eh,

**Luiz Morais:** Se nós chegarmos a fazer isso antes de vocês definirem isso,

**Gustavo Bertolino:** análise

**Luiz Morais:** daí a gente pode seguir nesse padrão. Quando vocês repatorarem já leva tudo junto, né?

**Gustavo Bertolino:** boa. É porque assim, quando ele aperta o botão lá pendciar ou rejeitar, vai atualizar justamente esse subcurso de análises aqui. E dentro dele, um recurso sub, um recurso aninhado aqui, ele tem esse análisis group e o análise items. E aqui a gente vai colocar o ID daquela lista de motivos, porque vai ter um outro subrecurso com a listagem de motivos e os respectivos IDs. E aí quando ele for fazer um aquele dropd ali de listagem de motivos, ele vai puxar aquela lista de motivos da Lap, vai ter um ID para cada uma delas, ele vai escolher. Hora que ele escolher vai persistir nesse subrecurso aqui, o ID que ele escolheu do motivo e aí os outros status ali, etc.

  
  

### 00:26:42

  

**Gustavo Bertolino:** De maneira a ficar normalizado as coisas do tipo, aqui só vai ter o ID do motivo nesse subrecurso aqui de análise. Aí vai ter um outro subrecurso chamado análisis reason. Aí lá dentro vai ter um vários outros campos dessa desse ID que foi persistido aqui de motivo, tá? Então, só antecipando como que vai ser essa estrutura para vocês, tá? Aqui só tá mocado porque eh a gente não tem isso definido ainda, mas é basicamente isso, tá? Dentro do subrecurso análise vai ter outros, vai ter aquele objeto alinhado de análise item e lá dentro vai ser persistido o motivo que ele escolher aqui, tá?

**Guilherme Malinski:** Ô Gu, uma dúvida. Eh, ali na tem uma aba antes dessa que é aquela que aparece a lista de de motivos que você tinha mostrado, a lista de tarefas que podem acontecer. Você tem ela aí?

**Gustavo Bertolino:** Vou pegar

**Guilherme Malinski:** Acho que é isso aí lerenciador. Eh, a nossa tarefa,

**Gustavo Bertolino:** aqui.

**Guilherme Malinski:** dado que ela vai vir de uma política por um GRE zone, a gente também tem que ser responsável para fazer ela aparecer aqui. Como que funciona?

**Gustavo Bertolino:** Ah, eu acho que aí é parte de uma uma análise que foi rodada via política,

  
  

### 00:27:50

  

**Guilherme Malinski:** É porque no nosso caso você tá puxando a vistoria do do inspection porque a gente consegue saber a

**Gustavo Bertolino:** né?

**Guilherme Malinski:** partir do segmentador, né, que ele caiu lá em algum lugar, ele vai precisar fazer vistoria, certo? Não precisa de política para exentar de vistoria,

**Gustavo Bertolino:** Uhum.

**Guilherme Malinski:** tipo, ele é um uma análise do segmentador do lead lá,

**Gustavo Bertolino:** É,

**Guilherme Malinski:** certo?

**Gustavo Bertolino:** mas tá falando da esteira atual. na esteira nova, quando ele tiver a isenção rejeitada, ele vai cair para uma, ele vai ter uma vai ter um fluxo no backend que vai criar já uma já vai criar uma tarefa de backoffice para vistoria, porque ele não foi isento de vistoria. Então, no na esteira nova vai ser

**Guilherme Malinski:** Certo? Tá?

**Gustavo Bertolino:** assim.

**Guilherme Malinski:** E aí o nosso fluxo aqui, a gente precisa consultar de uma política o resultado e pegar o G zone dela e aí a gente vai ter que definir a tarefa aqui e lá também, né? que eu tô

**Gustavo Bertolino:** É, tipo, eu acho que quando rodar uma política que é uma análise,

**Guilherme Malinski:** entendendo.

**Gustavo Bertolino:** né, automática e de Greay Zone, já vai aparecer em outro quadro, acho que no quadro ali de detalhes da proposta, onde tem um uma Tab de

  
  

### 00:28:50

  

**Luiz Morais:** Mas Grezone tá tá quando consulta com Grezone não tem nada

**Gustavo Bertolino:** análise.

**Guilherme Malinski:** Não, acho que

**Luiz Morais:** aí.

**Gustavo Bertolino:** É,

**Guilherme Malinski:** não.

**Gustavo Bertolino:** então aí acho que vocês, por exemplo, em detalhes de proposta é que não tá

**Guilherme Malinski:** Não, é que aí aí é outra coisa, Gu.

**Gustavo Bertolino:** aparecendo.

**Guilherme Malinski:** A nossa política, ela vai ser exclusiva de trust pra gente ter o resultado de cada componente, sabe? A gente vai ter pro de renda, pro de residência,

**Gustavo Bertolino:** Да.

**Guilherme Malinski:** então não vai ter nada, não tem nada vinculado aí dentro hoje com política. O não é a orquestração que vai chamar, pelo que eu tô entendendo, é a gente que vai

**Luiz Morais:** É, eu achei até o filtro, mas quando a gente consulta não tem nada,

**Guilherme Malinski:** ter,

**Luiz Morais:** como se nunca tivesse passado nada ainda.

**Gustavo Bertolino:** Talvez é o status, porque aqui só pega o status aguardando a análise.

**Guilherme Malinski:** tá?

**Gustavo Bertolino:** Então

**Guilherme Malinski:** Ô, ô, Ronaldo, aqui não sei se você vê,

**Gustavo Bertolino:** lá

**Guilherme Malinski:** mas eh um futuro ali paraa orquestração. Eh, orquestração seria responsável por chamar a API de Trush para consultar o resultado de uma política ou é a gente que já manda através de algum return e alguma coisa

  
  

### 00:29:45

  

**Gustavo Bertolino:** se

**Guilherme Malinski:** ali paraa esteira? Eu não sei, cara. Tô com muito

**Gustavo Bertolino:** então se vocês precisam criar uma tarefa vinculada a essa a esse fato, a esse essa consequência de ter dado Grazor na política.

**Guilherme Malinski:** pouco.

**Gustavo Bertolino:** Então vou, deixa eu pensar. É, o orquestrador já tem uma inteligência ali para, por exemplo, a partir de uma tarefa, a partir de um step tal, ele cria uma tarefa aqui nesses lá nesse subrecurso análises. Quando essa quando essa tarefa subrecurso análise está com status created, ele vai aparecer nessa listagem aqui. Então, talvez não esteja aparecendo para vocês porque não tá com o status correto ali no quesito tarefa. Então, são duas coisas. A partir desse step aí, desse status que você falou da da política que ela deu GRON, precisa ter algum fluxo ali de back endar uma tarefa a partir desse desse eh desse efeito aí de política greyzone. Aí, beleza, criou uma tarefa, ela precisa estar com o status created para aparecer aqui de maneira automática nessa nessa listagem de gerenciador de atividades. Então o que a gente fez lá, o que a gente fez paraa vistoria foi basicamente isso, tá?

  
  

### 00:31:02

  

**Gustavo Bertolino:** A partir do step backoffice, uma vez que deu rejected na isenção de vistoria, é criado um step backoffice e o próprio orquestrador junto com a low application ali, o sistema low application já se resolve para criar uma tarefa aí, um sub que é justamente no subcurso análises, uma tarefa de backfice, de vistoria. Aí ela passa a popular aqui esse essa listagem.

**Guilherme Malinski:** Hoje tem step para residência e renda já na no orquestrador.

**Gustavo Bertolino:** Tem,

**Ronaldo Dias:** Tem,

**Gustavo Bertolino:** tem,

**Ronaldo Dias:** tem. Pera aí que eu passo os nomes.

**Gustavo Bertolino:** tem sim.

**Luiz Morais:** Tá mapeado no fronte. Falta só o temporal aí. I faltava,

**Gustavo Bertolino:** Então é legal.

**Luiz Morais:** né? Não sei se já fizeram ontem.

**Gustavo Bertolino:** Como que é, Luiz?

**Luiz Morais:** Até não sei se mudou ontem, mas tava mapeado no frontal IO fazer aquela questão mais de

**Gustavo Bertolino:** Ah,

**Luiz Morais:** back.

**Gustavo Bertolino:** então pode ser justamente o que vocês já estão fazendo de widit ali, que eu vi que o Vini tava puxando e aí faltou a perninha ali do do orquestrador ter esse step ali para ele saber o que fazer,

  
  

### 00:31:58

  

**Luiz Morais:** Isso. Ele não bate ainda.

**Gustavo Bertolino:** né?

**Luiz Morais:** Ele não bate ainda no fluxo, tá? Tem um código de fronte,

**Gustavo Bertolino:** Ah,

**Luiz Morais:** mas o lead form ainda não não conhece ele.

**Mateus Alcova:** É,

**Gustavo Bertolino:** ô,

**Mateus Alcova:** o Vini falou que já já tá retornando,

**Gustavo Bertolino:** ô.

**Mateus Alcova:** sim.

**Luiz Morais:** Já fizeram esse ontem?

**Mateus Alcova:** Então, o que já deve tá tornando.

**Gustavo Akira Uekita:** Ja.

**Luiz Morais:** Ontem fizeram ontem.

**Gustavo Bertolino:** Ah, legal.

**Mateus Alcova:** É.

**Gustavo Akira Uekita:** Sì.

**Gustavo Bertolino:** Ô, ô, Gui,

**Luiz Morais:** Boa.

**Gustavo Bertolino:** mas só voltando ao seu ponto,

**Gustavo Akira Uekita:** M.

**Gustavo Bertolino:** acho legal ter uma conversa com o orquestrador, com com o time de orquestration, justamente para alinhar essa implementação que se vocês precisam, caso seja esse o cenário que eu trouxe, tá? Do tipo, ah, eu tenho uma, sei lá, uma gray zone para uma política que XPTO, ah, eu quero criar uma tarefa de backoffice a partir desse desse desse status. Ah, então o já tem uma inteligência ali, já tem uma estrutura dentro do orquestrador mais low application para fazer um esse vínculo, tá?

  
  

### 00:32:49

  

**Gustavo Bertolino:** do tipo tem uma step e tal, crie uma tarefinha aqui de backoffice caso esse step tenha dado raise,

**Luiz Morais:** Boa.

**Gustavo Bertolino:** coisa do

**Luiz Morais:** Essa parte acho que o Cláudio nos ajuda a olhar como tá sendo feito no de vocês.

**Gustavo Bertolino:** tipo.

**Luiz Morais:** E aí, basicamente vai mudar o o gatilho que é o status de

**Gustavo Bertolino:** Boa.

**Henrique Luiz Sousa:** Boa.

**Luiz Morais:** gris.

**Gustavo Bertolino:** Ah,

**Guilherme Malinski:** M.

**Gustavo Bertolino:** bem, eh, importante lembrar,

**Henrique Luiz Sousa:** Ja.

**Gustavo Bertolino:** pessoal, que paraa vistoria esse botão aqui de penciar, e aí foi uma decisão de produto, tá? produto eh acatou o que o que eles o que eles trouxeram lá de de alinhamento com com operação. Esse botão, por enquanto, ele está fazendo o quê? Um rejected por trás dos panos. Ou seja, no backend ele vai atualizar a tarefa lá que já foi criada para rejected. E aí dentro desse sub, dentro daquele campo lá, daquele objeto análise item, vai ter um motivo específico que vai fazer o orquestrador diferenciar. Ah, é uma recusa, mas é uma recusa com motivo só para fazer um refluxo, por exemplo, para diferenciar justamente o o penciar, que é uma recusa, porém passiva de refluxo, de um reprovar, que é um é um rejeitar mesmo, é tipo, ó, eu tô recusando, é um rejected também para tarefa, porém é ela é ela é ela é não retentável, ela não tem refluxo.

  
  

### 00:34:06

  

**Gustavo Bertolino:** Então, aí para eh para esses casos seria o orquestrador pegaria esse motivo, falar: "Ah, pera aí, uma recusa, mas é um motivo não retentável, então eu descarto a LAP, por exemplo."

**Luiz Morais:** Essas informações que persistem aí,

**Gustavo Bertolino:** Então,

**Luiz Morais:** elas elas ficam no aí no backofice ou a gente teria que persistir e consultar o nosso

**Gustavo Bertolino:** ah, tipo,

**Luiz Morais:** serviço?

**Gustavo Bertolino:** a gente tá vendo de aí é uma implementação que eu tô puxando agora, tá? do tipo, se eu escolho aqui a lista de motivos, vai ter um pré, vai ter um comentário associado a esse motivo que já vai pré-preencher esse campo aqui de comentário. E aí quando ele pendar, por exemplo, aqui vai ficar persistido nesse campo de notas aqui, tá? Então essa essa é uma implementação que eu tô puxando agora para vistoria, que vocês também poderiam reaproveitar ali no na TEAB de vocês, vocês poderiam fazer da maneira como vocês escolherem ali ou decidirem, tá? Mas paraa vistoria vai ser dessa forma, tá? Eh, uma vez que ele escolheu o motivo, vai vir um comentário aqui já pré-preenchendo essa essa esse campo e aí quando

  
  

### 00:35:06

  

**Ronaldo Dias:** Ja.

**Gustavo Bertolino:** ele confirmar aqui, pendenciar, por exemplo, essa esse motivo,

**Ronaldo Dias:** Eu

**Gustavo Bertolino:** ele vai ele vai ser replicado aqui para esse para essa tab de notas. Ah,

**Ronaldo Dias:** acho que o mesmo fato,

**Gustavo Bertolino:** atualmente que tá sendo o que o que ocorre atualmente, tá, Luiz? Só para responder.

**Ronaldo Dias:** viu?

**Gustavo Bertolino:** Quando eu faço aqui, por exemplo, escolho o motivo aqui e preencho o comentário, quando eu dou um reprovar o pendenciar, ele tá salvando. Atualmente ele tá salvando dentro desse subrecurso aqui,esse subrecurso não, desse campo aqui de análises chamado observations. E ele concatena o motivo com o comentário que você colocou lá. Só que isso aqui vai mudar pelo menos para nossa pra nossa TEB aqui de vistoria, tá? Aí vai ser da maneira como eu falei aqui, como eu expliquei.

**Guilherme Malinski:** Eh,

**Gustavo Bertolino:** Ah,

**Guilherme Malinski:** pode falar

**Gustavo Bertolino:** e vai ter uma uma uma segunda evolução, é tipo, vai ter esse eh campo aqui de comentário que vai ser preenchido a partir do do que você escolher de motivo. Então, escolhendo o motivo,

**Henrique Luiz Sousa:** Ja.

  
  

### 00:36:12

  

**Gustavo Bertolino:** vai ter um comentário respectivo aqui sendo pré-preenchido e vai ter um segundo campo que é eles entendem que é interno, que vai também tá aqui disponível pro analista colocar, mas não vai aparecer em lugar nenhum aqui na

**Guilherme Malinski:** Boa. Esse daí eh eu passei para eles,

**Gustavo Bertolino:** tela.

**Guilherme Malinski:** tá? já na versão atualizada que design passou, tá? Pra gente fazer dessa forma lá, porque pra gente assim importante ter a mensagem pro analista e a mensagem interna sobre o motivo, tá? Pros nossos aqui. Então, a gente já vai construindo nessa estrutura que você falou aí.

**Gustavo Bertolino:** Ah,

**Guilherme Malinski:** Uma dúvida, tá? A gente tem também um visualizador de lápis,

**Gustavo Bertolino:** boa.

**Guilherme Malinski:** que lá teria o status sobre cada documento. A gente tá priorizando isso pra vistoria agora também, porque eu não sei, não sei o esforço pra gente priorizar para cá da correria. Você você vê algum impacto?

**Gustavo Bertolino:** É, a gente não olhou essa parte ainda, tá?

**Guilherme Malinski:** Tá. Ô Ronaldo, você viu algum lá,

**Thiago Kido:** Não, o o visualizador de lápis basicamente vai aproveitar isso que o que o Gustavo

  
  

### 00:37:04

  

**Guilherme Malinski:** cara?

**Thiago Kido:** tá fazendo,

**Gustavo Bertolino:** o

**Thiago Kido:** aquele aquele cardzinho lá.

**Luiz Morais:** Mas consultar da mesma fonte, néicamente.

**Thiago Kido:** É, ele vai consultar de inspection e vai exibir a mesma

**Guilherme Malinski:** Ah,

**Thiago Kido:** coisa.

**Guilherme Malinski:** sobre a tarefa eu consigo reaproveitar o resultado dela, né, da análise ali. Entendi. É, dá para reaproveitar o que fizer aí mesmo para lá,

**Thiago Kido:** É.

**Guilherme Malinski:** porque lá é muito simples, né? É o nome da do documento, da tarefa ali, né, que vai tá tendo da TEB e um status sobre ela, né, o visualizador de lá. Não dá para tomar decisão, não dá para ver nada. Já dá para ver o motivo, acho lá que a gente tinha mapeado, o motivo caso recusado, o motivo caso esteja pendente alguma coisa, mas dá dá para replicar sim, pô. Vai ser tranquilo

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** depois,

**Gustavo Bertolino:** Mas você fala de uma listagem de motivos para essa para essa vistoria, por exemplo.

**Ronaldo Dias:** Eh,

**Guilherme Malinski:** não é? Que tipo assim, essa daí mesmo de vistoria,

  
  

### 00:37:55

  

**Gustavo Bertolino:** Вот.

**Guilherme Malinski:** uma vez que você aprova essa vistoria, lá no visualizador de lata, ela vai ter que ser tipo uma listinha que tem uma vistoria e o status daquela vistoria.

**Ronaldo Dias:** então vamos lá, gente. Isso aqui eh a gente vai precisar de uma outra aba que ainda não existe, tá? Pra gente poder mostrar tipo o histórico de decisões assistidas. desse cliente,

**Gustavo Bertolino:** Hum.

**Ronaldo Dias:** tá? Por enquanto não vai ter,

**Gustavo Bertolino:** É, eu tô entendendo aqui. Exato. Eu tenho a mesma visão que o Ronaldo, porque assim, uma coisa é o a TEB de historia aparecer lá no detalhe de proposta,

**Ronaldo Dias:** tá?

**Gustavo Bertolino:** que é o que o Kid é a mesma, é a mesma Tebre, mas agora um histórico, tipo um uma sequência ali de decisões de vistoria referente à vistoria, isso a gente não tá priorizando

**Ronaldo Dias:** Tá, mas tá no tá no radar.

**Gustavo Bertolino:** ainda.

**Ronaldo Dias:** A gente tem uma abinha lá no visualizador de propostas que é tipo,

**Guilherme Malinski:** M.

**Ronaldo Dias:** sei lá, tarefas, só que não são as tarefas para fazer, são as tarefas já realizadas,

**Gustavo Bertolino:** Já concluías,

**Ronaldo Dias:** tá? É um histórico mesmo, mas ainda não vai ter,

  
  

### 00:38:55

  

**Gustavo Bertolino:** é

**Ronaldo Dias:** não vai ter para R1 aqui,

**Guilherme Malinski:** Aí, aí uma dúvida.

**Ronaldo Dias:** tá?

**Guilherme Malinski:** Esse histórico aqui é diferente desse aí que a gente tá falando do visualizador, né?

**Ronaldo Dias:** Esse histórico é o histórico de steps da Lap, tá?

**Guilherme Malinski:** Perfeito. Tá bom.

**Ronaldo Dias:** Então ele é tá

**Gustavo Bertolino:** que é o que é o mesmo histórico que aparece lá no detalhes de proposta, tá? Ele tá tá aparecendo aqui da próxima forma porque foi decidido assim por

**Guilherme Malinski:** Beleza. Então, tá bom. Menos mal. Se se não se a gente ainda não tem a estrutura para lá ainda,

**Gustavo Bertolino:** enquanto.

**Guilherme Malinski:** acho que pra gente ir tranquilo também, né? Uma vez que o analista consegue ver por aqui pelo step também não tem blocker, né? Porque ele vai usar mais aqui do que lá, né?

**Gustavo Bertolino:** Ó, e só para não esquecer,

**Guilherme Malinski:** Mas beleza.

**Gustavo Bertolino:** pessoal, ô Gu, tá tá respondida essa parte.

**Guilherme Malinski:** Sim, sim. Valeu, viu, G?

**Gustavo Bertolino:** Beleza? Ó, pessoal, aqui também tem alguns arquivos que o pessoal de CJ Tools criou justamente para orientar o desenvolvimento, tá?

  
  

### 00:39:45

  

**Gustavo Bertolino:** inclusive sobre, especificamente sobre essa parte de decisão assistidas, como implementar novas tabs lá no naquele naquele esqueleto lá de detalhes de atividade, como que você apresenta uma tarefa para ela não mostrar os botões quando ela não tá passada ali, né, de ter um uma atuação do analista. E aí, inclusive também quando ela deve aparecer com algum tipo de botão pro analista eh atuar,

**Thiago Kido:** Ма

**Gustavo Bertolino:** né, quando ela pode ser completada, né? Então tem todo o contexto aqui, tá, pessoal, para vocês criarem novas tabs ali, seguindo boas práticas do que foi entendido, do que foi eh alinhado para esse componente aqui de decisão assistida, tá? Eh, ah, um outro ponto importante também, olha como é importante a componentização, né? Por exemplo, esse painel aqui de informações do veículo, ele tá aqui em resumo de proposta, só que ele também tá lá numa tab de veículo no detalhe de proposta. Então, tipo, é o mesmo componente sendo reutilizado em dois lugares diferentes, né? Então, esse componente aqui, ele tá dentro de asset, então é uma coisa que outros componentes podem reusar, tá? Então isso é importante para pra gente ter uma flexibilidade ali e o e maximizar o reuso dessas coisas que podem ser replicadas, né, que podem estar em diferentes lugares, né?

  
  

### 00:41:11

  

**Gustavo Bertolino:** E aí para essa TEB de vistoria aqui não é diferente, tá? Tipo, ela tá aqui mostrando os detalhes de vistoria, mas ela também vai ser usada lá no no nos detalhes de proposta, mostrando a mesma TB, sabe? Então é importante ter essa essa consciência ali de buscar com componentizar o máximo possível o que tá se criando, o que tá sendo implementado de novo aqui, tá?

**Ronaldo Dias:** E aqui, galera, dado o o time bastante crítico pra gente, Eh, vamos tentar reaproveitar o máximo que der. Surgiu algo que enroscou, botem na mesa pra gente conversar, tá? A gente conversa com a Érica, com o Gui, eh, tenta encontrar flexibilizações ali pra gente tentar chegar do outro lado dentro da data alvo ali que a gente tem do quarto, tá bom? Pra gente poder testar ali no dia 6 com esse fluxo rodando redondinho, tá bom? Então, às vezes o o até uma entrega de valor faseada, né, a gente talvez gastar um monte de energia, talvez para lidar com refluxo e com rayone, pendências e tudo mais, a gente não vai começar no dia 6 com esses processos rodando. Se o L for penciado ou negado, ele vai paraa esteira antiga, tá? Eh, então, putz, no pior cenário, eu não gostaria, né?

  
  

### 00:42:40

  

**Ronaldo Dias:** Quanto mais a gente sair redondinho, melhor. Mas dá pra gente fazer, daria pra gente ir pro ar sem algo tão robusto ali relacionado a isso,

**Henrique Luiz Sousa:** อ

**Ronaldo Dias:** tá? Para vocês terem um mindset que a gente deve perseguir aqui, tá bom?

**Luiz Morais:** Boa. Eh,

**Gustavo Bertolino:** О.

**Henrique Luiz Sousa:** О.

**Luiz Morais:** deixa eu fazer umas perguntas sobre fluxo para eh comparar o entendimento aqui, ver se precisa ter ainda alguma dúvida. Então, primeiro de tudo, vai o lead vai vir passando, bateu, por exemplo, residência.

**Gustavo Bertolino:** Угу.

**Luiz Morais:** Vamos tratar de residência. Nós precisamos primeiramente configurar lá pro orquestrador criar uma tesque quando bater em Grezone, por exemplo, né? Feito isso, vai aparecer aí no na consulta de decisões assistidas nessa área. Aí a gente vai poder consultar em contexto. Já tem até o R que já tem até um filtro de residência, né? Eh, então ela vai aparecer aí. Aí, ó, já tem residência. E aí a gente entrando nela vai aparecer aqueles componentes que no miolo a gente vai

**Gustavo Bertolino:** No.

**Luiz Morais:** configurar parecido com o de vocês, onde tem o nosso, onde vai ter o nosso aí para o analista ao abrir aquela janelinha de aprovar, de fazer o pré-carregamento das mensagens e tudo, quando ele aprovar ou reprovar essa mensagem ser persistida.

  
  

### 00:44:00

  

**Luiz Morais:** Nesse ponto pode ter comunicação entre o BFF do nosso serviço. Talvez a gente ainda vai conferir direitinho como é que vai ficar salvo as informações, mas basicamente o fluxo é daí, né? Pelo vem lead for bateu no no Idiget. O estado que o Id, óbvio que isso acontece outras coisas em background, vai na política, volta, né? Depois que chega em Grezone pode vir de decision tudo. Não importa o que acontece nesse meio, o que importa é que esse tem esse gatilho aí para que o orquestrador reconhecendo os o status de Grezone, ele mande chegue aí e a partir daí o analista aí ele vai eh aprovar ou reprovar e aí comunicar mais com algum

**Gustavo Bertolino:** tomar.

**Luiz Morais:** serviço nosso.

**Gustavo Bertolino:** É

**Luiz Morais:** Acho que o fluxo é basicamente esse. Não tem muito muita diferença,

**Gustavo Bertolino:** o

**Luiz Morais:** né?

**Henrique Luiz Sousa:** Yes.

**Luiz Morais:** Alguns detalhes mais internos aqui a gente vai correr atrás, mas o fluxo é esse mesmo,

**Gustavo Bertolino:** entendo que esse é o escopo, Luiz. Ele da, ele ele começa ali no status grezone da da do step ali.

**Luiz Morais:** né?

**Gustavo Bertolino:** A partir disso, é preciso é necessário criar uma tarefa de backoffice com status aqui inicial, né, para ele aparecer nessa listagem de maneira automática.

  
  

### 00:45:11

  

**Gustavo Bertolino:** Então o status lá é created,

**Luiz Morais:** Mhm.

**Gustavo Bertolino:** ele precisa aparecer para ele precisa desse status para aparecer aqui de maneira e automática. Uma coisa que eu não mostrei aqui é que quando ele aparecer aqui, qualquer analista vai poder ver e não tem um conceito de caracterização ainda pronto, tá? Isso vai ficar vai ficar para uma evolução. Então qualquer analista pode pegar essa tarefa e entrar aqui nela e aí vai ter justamente a implementação de vocês e aí vai ter um botão aqui de assign, ou seja, ele vai atribuir para ele a tarefa primeiramente. Então isso também já tá implementado pelo pelo time, é para funcionar. Tanto é que eu já registrei aqui tarefa no meu nome para que ela

**Luiz Morais:** Nesse caso ele vai assinar a tesque já coisa que o backofice já já lida com tudo isso,

**Gustavo Bertolino:** Isso é isso já tá resolvido também não é escopo do que do que você falou agora,

**Luiz Morais:** né?

**Gustavo Bertolino:** tá? Então ele assim, ele fez o assign, vai aparecer para você e vai habilitar os botões, né? Porque só faz sentido ele ter uma análise uma vez que tá atribuído para algum analista. Aí uma vez que ele atribuiu, aí aparece alguns botões aqui.

  
  

### 00:46:10

  

**Gustavo Bertolino:** Isso também já tá meio que essa lógica já tá meio que pronta ali no no backoffice, tá? para quando tiver um assign. Aí de fato ele mostra esses componentes aqui de botão, modal e etc. E aí uma vez que ele toma a decisão, é persistido a decisão lá no subrecurso de análises. E aí dois pontos importantes, precisa alinhar com o pessoal de orquestração como que vai ser essa criação da tarefa para vocês. Ah, a partir do step, sei lá, da política X GR zone. Ah, beleza. Então, precisa criar uma tarefinha. Aí, segundo ponto, essa listagem de motivos a gente tá ainda eh alinhando

**Luiz Morais:** Essa tarefa que você fala já seria pro próximo, por exemplo, porque hoje hoje aprovado,

**Gustavo Bertolino:** ali

**Luiz Morais:** reprovado grison, a gente manda, alguém já consome daí, né? E toma a decisão. Dessa parte aí vai ter mais algum algumas coisas que vão acontecer. E essa tarefa que você fala seria pro próximo, para quem já consome essa decisão de hoje,

**Gustavo Bertolino:** aí eu tô imaginando como é o p\*\*\*

**Luiz Morais:** consumir também.

**Gustavo Bertolino:** de você.

  
  

### 00:47:10

  

**Gustavo Bertolino:** Eu tô eu tô eu tô conjecturando, tô pensando como que seria o fluxo de vocês caso seja necessário a atuação de um analista.

**Luiz Morais:** Hum.

**Gustavo Bertolino:** Então, por exemplo, ah, deu algum rayon em alguma política X de documentoscopia ou de

**Luiz Morais:** Seria para onde vai depois de que isso acontecer,

**Gustavo Bertolino:** trust? É,

**Luiz Morais:** né?

**Gustavo Bertolino:** por exemplo, qual que é o qual que é a sequência, a consequência, né, do tipo, ah, eu tenho um step GR zone aqui que é de interesse de vocês de trust e a partir disso, eu quero criar uma tarefa aqui no backoffice para um analista atuar. Então entendo que a permin ali vai ser nesse momento, tipo, ó, a partir desse step, dessa política que eu dou Greyzone, vai ter um step correspondente e esse step vai ter que saber criar uma tarefa de de backoffice ali nesse momento. Por quê? É nesse momento que que o que que é de interesse eh de vocês ter uma tarefa de backoffice. Então é nesse momento que tem alinhar com o pessoal de orquestration ali para para orientar eles. Ó pessoal, a gente tem uma demanda aqui que precisa de uma tarefa de backoffice nesse momento aqui do GRE zone desse step e tal.

  
  

### 00:48:12

  

**Luiz Morais:** Boa. Então, falando mais em alto nível,

**Gustavo Bertolino:** Aí

**Luiz Morais:** eu seria ver qual se vai precisar criar alguma tese. Por exemplo, quando analista aprovar ou reprovar, você vai criar outra testa também para passar

**Gustavo Bertolino:** é porque aí aí exatamente porque o passo seguinte é justamente o analista entrar aqui nesse nessa tele gerenciador de atividades e ver ó, poxa,

**Luiz Morais:** adiante.

**Gustavo Bertolino:** tem uma tarefa aqui de de documentoscopia, de documento. Ah, deixa eu entrar aqui. Aí ele entra, faz o assign para ele e aí ele faz a atuação aqui de reprovar, penciar esse documento que ele precisa fazer.

**Luiz Morais:** E depois dessa atuação também pode ser necessária outra tese para passar adiante o fluxo, né?

**Gustavo Bertolino:** É, por exemplo, aí de novo, né? Quando tem uma aprovação, esse status vai ser eh atualizado, por exemplo, para rejected ou approved e já tem uma estrutura lá no orchestrator para olhar esse status e faz tomar uma decisão que ele precisa lá.

**Luiz Morais:** fazer alguma

**Gustavo Bertolino:** É, entendeu?

**Luiz Morais:** coisa.

**Gustavo Bertolino:** Então tem tem essa tem essa integração, tá? de orchestrator com step, criar uma tarefa e a partir de uma atualização de tarefa tem uma estrutura dentro do do da low

  
  

### 00:49:08

  

**Luiz Morais:** Uhum.

**Gustavo Bertolino:** application para também atualizar o step. Uma vez que foi, por exemplo, eh aprovada a a tarefa aqui, o subcurso análise, a o a própria L application já vai se encarregar de, ah, eu preciso atualizar o step talped aqui da tarefa. Então tudo isso já foi meio que estruturado pelo time de orquestration, mas é interessante a gente ter uma conversa com vocês pra gente entender qual que é a necessidade de vocês, pra gente ver se ah, precisa de algum ajuste aqui na estrutura, nessa lógica que a gente já tem, ah, não, eh, já tá pronto, já consegue atender o fluxo de de trust também. Então, precisamos ter essa conversa para alinhar esses essas essas duas pontas, né, do tipo Rayone, preciso criar uma tarefa de backoffice. Ah, depois o analista atuou e deu um rejected ou um approved, essa tarefinha vai atualizar um step e tal. Ah, qual que é o step que precisa atualizar? Então isso precisa ser alinhado

**Luiz Morais:** Isso porque hoje por exemplo,

**Gustavo Bertolino:** também.

**Luiz Morais:** vem aí dá um approve direto, já acontece alguma coisa com esse approve, mas vai criar assim um novo fluxo em que ele pode vir zone depois do grzone outra approved nesse momento pode o greyzone não sei tá aberto tá fechado, depender do status a gente vai ter que rever esse status aí também ou seja essa uma mudançazinha nesse

  
  

### 00:50:29

  

**Gustavo Bertolino:** É,

**Luiz Morais:** nessa vai criar um outro caminho,

**Gustavo Bertolino:** é,

**Luiz Morais:** a gente vai precisar talvez reconfigurar alguns steps aí desse novo caminho,

**Gustavo Bertolino:** seria um, é,

**Luiz Morais:** né? Acho que

**Gustavo Bertolino:** seria um us case novo para essa lógica aqui do,

**Luiz Morais:** mas

**Gustavo Bertolino:** para essa lógica de de uma tarefa do status dela ser atualizado. atualizar alguma coisa no

**Luiz Morais:** eu acho que mais na hora lá,

**Gustavo Bertolino:** step.

**Luiz Morais:** quando a gente conferir direito como é que tá eh mais no no código, mais no nas configurações, vai ficar mais claro o que tem que ser feito,

**Gustavo Bertolino:** Boa. É, o que é importante separar são os escopos,

**Luiz Morais:** né?

**Gustavo Bertolino:** tá? Uma coisa é vocês focarem no no nessa nessa tela aqui, nessa parte do da tarefa de vocês. Então, por exemplo, ah, aqui eu vou ter uma tab nova com os mesmos botões para provar, rejeitar que vai atualizar lá o o subrecurso análise. Beleza? Isso é isso é um escope. Outro escopo é justamente essas pontas que eu falei, tá? Ah, como que o orchestration, a a low application vai reagir a essas essas decisões aqui,

  
  

### 00:51:25

  

**Luiz Morais:** reagir a essa esse novo

**Gustavo Bertolino:** tá?

**Luiz Morais:** О.

**Gustavo Bertolino:** E qualquer dúvida, pessoal, tipo, podem me pingar. O Mateus Alcova também tá tá bastante por dentro do front ali. Pessoal de CJUS também ajuda bastante, tá? O Kauan, ele domina bastante a implementação aqui do que ele fez mais para para atender as diferentes BU, né? Essa parte mais genérica é o time de CJUS que que toca, tá? Então podem podem nos pingar aí para qualquer dúvida, tá? E se vocês tiverem mais dúvida também, dado tempo, dado que o tempo já estourou, mas eu eu tô eu tô à disposição aí,

**Luiz Morais:** Eu já, a gente já conversou sobre o fluxo completo.

**Gustavo Bertolino:** tá?

**Luiz Morais:** Tem algumas coisas que eu acho que não dá muito para aprofundar aqui, senão a gente já entraria na especulação. Acho que mais no quando a gente começar a ver o código,

**Gustavo Bertolino:** Aham.

**Luiz Morais:** começou a ver na prática esses pontos aí, provavelmente vai surgir mais coisas, mas para mim eu já entendi o fluxo de ponta a ponta, já entendi principalmente as lacunas que a gente tem que atuar aí.

**Gustavo Bertolino:** Aham.

  
  

### 00:52:35

  

**Gustavo Bertolino:** Perfeito, cara. Ó, inclusive, o que é interessante vocês fazerem é desenharem bem o fluxo como vocês querem antes de qualquer tecnologia, sabe? Tipo, é o que eu fiz aqui, né? Entender, por exemplo, ah, a partir do botão lá que o cara apertar, o que que vai acontecer por trás dos panos? E aí eu fui segmentando por por contextos também do tipo, ah, o que acontece no backofice, o que acontece na LAP e o que que o que vai acontecer depois lá no orquestrador e na BU, né? Então tem tem caminhos aqui. É, se eu quiser, se vocês quiserem, inclusive eu posso passar esse desenho que acho que boa,

**Luiz Morais:** Boa. Se puder passar esse link

**Gustavo Bertolino:** porque acho que pro contexto de vocês, essa parte aqui da decisão do cara apertar o botão lá e o que vai acontecer em todo esse fluxo

**Luiz Morais:** aí,

**Gustavo Bertolino:** aqui, eh, eh, por em sequência, né, logo em seguida. É importante para vocês terem bastante claro assim, né? Porque tem bastante coisa já implementada lá na Low Application justamente para para fazer o fluxo seguir adiante após essas decisões, tá?

**Luiz Morais:** boa.

  
  

### 00:53:38

  

**Luiz Morais:** Depois da dele, a gente vai tentar fechar esse planejamento todo aí, eh, desses pontos.

**Gustavo Bertolino:** É,

**Luiz Morais:** Provavelmente a gente vai documentar em TXT aqui para poder subir uma MVP rápido.

**Gustavo Bertolino:** cara,

**Luiz Morais:** Depois a gente melhora essas docs,

**Gustavo Bertolino:** é melhor porque no miro um um software proprietário,

**Luiz Morais:** mas nós vamos.

**Gustavo Bertolino:** eu não tenho aqui como colocar um uma um desenho em formato de de texto, né?

**Luiz Morais:** Aham.

**Gustavo Bertolino:** Então é interessante mesmo, cara, colocar em XML

**Luiz Morais:** Vamos só deixar planejadinho para evitar retrabalho,

**Gustavo Bertolino:** ali.

**Luiz Morais:** mas fazer aquele MVP, principalmente de documentações, postergar tudo que for possível e depois a gente deixa mais

**Gustavo Bertolino:** Ó, e aqui, Luiz, por exemplo, eu mapeio toda aquela estrutura que eu falei para você,

**Luiz Morais:** refinado.

**Gustavo Bertolino:** ó, tipo, a partir do da atualização da tarefa, já tem ali uma lógica dentro da low application para atualizar o step também, tá? E aí o orquestrador diante disso, ele vai tomar uma decisão, né? Tá,

**Luiz Morais:** Deixa eu até tirar print dessa área aqui, que é uma área que a gente tem que pesquisar,

**Gustavo Bertolino:** dá

**Luiz Morais:** que a gente vai ter que atuar talvez em duas partes, né?

  
  

### 00:54:33

  

**Luiz Morais:** A parte do trigger pro GR zone e a parte do pós

**Gustavo Bertolino:** isso são as duas pontas, tá? Lá no início, quando vai ter o gray zone e no final aqui o que que vai acontecer logo logo após a atualização da

**Luiz Morais:** aprovação.

**Gustavo Bertolino:** tarefa. Então aqui eu mapei, eu mapei justamente para pro nosso time aqui ter bem claro isso, tá?

**Luiz Morais:** Boa. Se puder colocar o link. Ah, já colocou, né?

**Gustavo Bertolino:** Já já coloquei o link aí no na conversa, tá? Que é desse miro que eu tô mostrando agora.

**Luiz Morais:** Boa. Tá legal. Na minha parte é a gente correr aqui para para já para para para começar implementação e aí com certeza a gente vai te perturbar bastante aí no em cada passo aí,

**Gustavo Bertolino:** Beleza,

**Luiz Morais:** em cada etapa.

**Gustavo Bertolino:** fechou, cara. Fiquem fiquem à vontade.

**Henrique Luiz Sousa:** Boa,

**Gustavo Bertolino:** Tô à disposição, pessoal.

**Henrique Luiz Sousa:** maravilha. Eh, Gustavo, obrigado pelo pela aula aí que que você deu pra gente, cara.

**Luiz Morais:** Ja.

**Henrique Luiz Sousa:** Valeu. Eh,

**Luiz Morais:** Eu não.

**Henrique Luiz Sousa:** aproveitar rapidinho só com com o pessoal de Trust,

**Gustavo Bertolino:** p\*\*\*\*.

**Henrique Luiz Sousa:** o o Mateus vai ajudar a gente em Inercer aqui na construção dessas telas de backoffice, tá? Então, acho que vale, Luí, você já puxar um um um papo com o Mateus ali, combinar a a melhor forma aí para vocês se dividirem e para pra gente conseguir avançar com essas telas.

**Luiz Morais:** Boa. Vou pingar.

**Henrique Luiz Sousa:** Boa, fechou. Valeu,

**Gustavo Bertolino:** Valeu,

**Henrique Luiz Sousa:** gente.

**Gustavo Bertolino:** pessoal.

**Ronaldo Dias:** Valeu,

**Guilherme Malinski:** Valeu,

**Gustavo Bertolino:** Bom trabalho aí.

**Ronaldo Dias:** galera.

**Luiz Morais:** Valeu,

**Gustavo Akira Uekita:** Pessoal,

**Mateus Alcova:** Valeu, galera.

**Gustavo Akira Uekita:** bom trabalho.

**Luiz Morais:** pessoal.

**Mateus Alcova:** Abraço aí.

**Thiago Kido:** Рź.

**Luiz Morais:** At mais. Co?

**Thiago Lobo Da Silva:** Valeu, pessoal.

  
  

### A transcrição foi encerrada após 00:56:23

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
# **ð Observações**  

https://github.com/Creditas/funding-eligibility-selection-frontend/pull/271 ago. 12, 2026

## **Bloqueio de Eventos CDP**

convidado [Alexandre Keller Albalustro](mailto:alexandre.keller@creditas.com) [Victor Valar](mailto:victor.valar@creditas.com) [Fabricio D'Morison Da Silva Marinho](mailto:fabricio.marinho@creditas.com) [Andre Akira Kusaba](mailto:andre.kusaba@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Carlos Gabriel Sluzala](mailto:carlos.sluzala@creditas.com) [Charley Oliveira](mailto:charley.oliveira@creditas.com) [Heron Ghellere Slovinski](mailto:heron.slovinski@creditas.com) [Leandro Varella Tocachelis](mailto:leandro.tocachelis@creditas.com) [Leonardo Cruz](mailto:leonardo.cruz@creditas.com) [Marcela Mele Lucato Siffert](mailto:marcela.lucato@creditas.com) [Matheus Lima](mailto:matheus.lima@creditas.com) [Nathalie Lopes](mailto:nathalie.lopes@creditas.com) [Olívia Gabardo](mailto:olivia.cruz@creditas.com) [Rodrigo Antas](mailto:rodrigo.antas@creditas.com) [Thyago Ranzula Nemeth](mailto:thyago.nemeth@creditas.com) [Vanderson Wilson Da Rosa Nunes](mailto:vanderson.nunes@creditas.com) [Fabiana Mendes (Fabi)](mailto:fabiana.mendes@creditas.com) [Jonattas Pedroso](mailto:jonattas.pedroso@creditas.com) [Adriano Goncalves Da Silva](mailto:adriano.silva1@creditas.com) [~~Andre Da Silva Cardoso~~](mailto:andre.cardoso@creditas.com)

Anexos [Bloqueio de Eventos CDP](https://calendar.google.com/calendar/event?eid=NGNwbm1hdjNldXQ2NnBuY24ybnZkY3ZpbGggdmljdG9yLnZhbGFyQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?usp=drive_web&tab=t.10pjvlxcnrby) 

  
  

### **Resumo**

A mudança na governança de eventos da CDP e a nova arquitetura do User Tracker foram consolidadas.  
  
**Nova Governança de Eventos**  
A partir de 01/10, a CDP exigirá validação rigorosa de esquemas para eventos. Eventos fora do padrão serão bloqueados ou enviados para quarentena.  
  
**Padrões e Dados Obrigatórios**  
Campos como aplicação, unidade de negócios e jornada tornaram-se obrigatórios. Flexibilidade foi concedida para eventos de visualização de página caso o preenchimento seja impossível.  
  
**Arquitetura do User Tracker**  
A nova plataforma User Tracker centralizará a ingestão de eventos para reduzir a dependência da Segment. A arquitetura permitirá o armazenamento interno e facilitará a integração com o Data Lake.

  
  

### **Próximas etapas**

  - \[The group\] Revisar eventos: Analisar os eventos relatados como violacoes ou nao planejados junto ao time de engenharia antes da data de bloqueio.
  - \[The group\] Ajustar esquemas: Submeter pull requests no repositorio de esquemas ou corrigir o envio dos eventos para alinhar com a taxonomia exigida.
  - \[Victor Valar\] Adicionar ao grupo: Incluir a colaboradora no grupo de comunicacao para garantir acesso aos links e documentacao da CDP.

  
  

### **Detalhes**

  - **Processo de Governança de Eventos na CDP e Bloqueios**: Victor Valar, atuante em Engineering na CDP (Customer Data Platform) junto com Fabricio D'Morison Da Silva Marinho, anunciou que a partir de 01/10 ocorrerá uma mudança no processo de governança de eventos. No modelo anterior, não havia validação de esquemas para os eventos enviados à Segment, permitindo que as aplicações enviassem payloads e taxonomias sem restrições. O novo objetivo é estabelecer uma taxonomia inédita, e a primeira etapa consiste em interromper o envio de eventos na taxonomia antiga por meio do congelamento dos esquemas atuais ([00:00:53](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.9r0yftasuvjo)) ([00:09:36](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.bf86h7v6rxkw)). Para isso, todos os eventos e propriedades (incluindo track, identify, page e screen) enviados à Segment deverão estar obrigatoriamente cadastrados no repositório \`CDP esquimas\` ([00:05:07](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.j9gsbppv44ue)). Caso ocorram violações ou envio de eventos não planejados, as transmissões serão bloqueadas ou omitidas. Os eventos bloqueados serão direcionados para uma source de quarentena denominada \`CDP quarenting zone\` na Segment, possibilitando um futuro reprocessamento e replay como último recurso ([00:06:56](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.tr0pufzak1aw)) ([00:13:35](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.lu0lmfhkhaaa)). Por outro lado, chamadas que resultem em dados omitidos (como o envio de traços, \*traits\* e propriedades não declaradas) acarretarão perda definitiva de informações, evidenciando a necessidade de aderir ao esquema em ambiente de stage ou validação local antes da produção ([00:08:13](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.w9oh43rvijc5)) ([00:15:16](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.lnq2th23lfoh)).
  - **Ferramentas de Validação e Relatórios de Violação**: Victor Valar detalhou que o processo de cadastro e validação de novos esquemas deve utilizar três \*skills\* desenvolvidas no repositório (\`skemafy\`, \`skemafy.plan\` e \`skemafy.apply\`), as quais geram artefatos intermediários e realizam checagens de duplicações e \*smells\* através do "Cludinho" (Cloud) ([00:05:07](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.j9gsbppv44ue)). Após essa validação automatizada, Victor Valar e Fabricio D'Morison Da Silva Marinho conduzirão revisões manuais de Pull Requests (PRs) para sanar problemas de modelagem ([00:06:56](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.tr0pufzak1aw)). Foram disponibilizados dois relatórios para auxiliar os times: um no Data Studio, focado em violações de esquemas existentes (como tipos incorretos ou ausência de campos obrigatórios), permitindo filtragem por aplicação, e outro no Google Sheets, voltado para eventos não planejados (não declarados), que futuramente serão visualizados diretamente na quarentena ([00:09:36](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.bf86h7v6rxkw)). Na Segment, as violações chegam como eventos \`violation generated\` na source \`schema violations\`, sem o payload original, razão pela qual o relatório unifica dados como o ID da mensagem e a aplicação para facilitar o diagnóstico ([00:13:35](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.lu0lmfhkhaaa)).
  - **Propriedades Obrigatórias e Impacto em Page View / Screen View**: Foi definido no repositório de esquemas que os campos \`application\` (aplicação), \`BU\` (Business Unit) e \`journey\` (jornada) são obrigatórios para os eventos. Victor Valar alertou que, atualmente, os eventos de \`page view\` e \`screen view\` não enviam as propriedades \`application\`, \`bu\` e \`journey\`; consequentemente, se o bloqueio fosse ativado imediatamente, todas as transmissões de PVW (Page View) e Screen seriam bloqueadas ([00:11:02](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.2lkyns90fdco)) ([00:15:16](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.lnq2th23lfoh)). Fabiana Mendes (Fabi) manifestou preocupação sobre o tema, explicando que no cenário de \*leadform\*, que atende a múltiplas BUs, há um script inserido na raiz onde o time não possui acesso à informação de \`journey\` no momento inicial, dado que o segmento de \*insurance\* possui mais de uma jornada e a definição ocorre via Flagsmith após o carregamento do script ([00:23:04](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.c44o628j2pci)). Como esses eventos de \`page view\` são genéricos (\*cruzão\*) e carecem de propriedades, eles seriam afetados. Em resposta, Fabricio D'Morison Da Silva Marinho e Victor Valar esclareceram que, embora os campos tenham sido estipulados para estancar o envio desordenado, a plataforma adotará flexibilidade ([00:24:04](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.daai2r18x0fc)) ([00:31:27](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.4vc7h8o81i9l)). Se o preenchimento de \`BU\`, \`application\` e \`journey\` for impossível ou demandar grande esforço em \`page view\`, os times poderão tratar o ajuste como um \*nice to have\* e negociar exceções com Victor Valar antes da data limite de bloqueio ([00:25:08](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.1igqghngdlzi)) ([00:31:27](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.4vc7h8o81i9l)).
  - **Inconsistências Críticas de Tipagem e Ajustes no Backlog**: Fabricio D'Morison Da Silva Marinho contextualizou que a CDP cresceu sem controle estrito, gerando legados complexos com eventos disparados por aplicações distintas que utilizam tipos conflitantes para a mesma coluna (por exemplo, valores monetários enviados ora como número, ora como string) ([00:16:51](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.s4l5zzyxecec)). Quando a Segment recebe tipos divergentes para um mesmo campo, ela grava o evento no histórico substituindo o valor incompatível por nulo, resultando em perda silenciosa de dados que prejudica a área de analytics ([00:26:04](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.cxsq9rccvfeg)). Victor Valar reforçou que a divergência de tipos é a pior violação existente e que os erros listados nos relatórios (como propriedades numéricas alinhadas contendo o caractere de cifrão \`$\` na frente) estão claramente incorretos e serão bloqueados se não forem corrigidos ([00:12:23](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.rh5tmhqsu3gj)) ([00:17:59](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.lis49xj1vg95)). Leonardo Cruz, ao avaliar os relatórios apresentados por Victor Valar, identificou um volume expressivo de inconsistências associadas aos times de \*acquisition\* e \*app\*, comprometendo-se a alinhar com a equipe para normalizar os eventos mais críticos antes de 01/10. Charley Oliveira indagou se haveria abertura de chamados ou intervenção automática caso algo crítico fosse bloqueado. Fabricio D'Morison Da Silva Marinho explicou que cogitou-se criar uma esteira de Inteligência Artificial integrada ao GitHub para apontar falhas nos repositórios, mas a ideia foi descartada pelo time no último mês, mantendo o fluxo de correção tradicional ([00:21:05](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.g24yffykdt7a)). Os times possuem duas alternativas para regularizar a situação até 01/10: ajustar o envio do evento diretamente na aplicação ou abrir um PR no repositório \`CDP esquimas\` para adequar a definição do esquema ([00:33:25](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.jdc14j1i3f0s)).
  - **Flexibilização de Atributos e Remoção de Campos Obrigatórios**: Como estratégia para mitigar o impacto da transição e reconhecendo a extensão do legado técnico, o time de dados adotou uma postura permissiva ([00:09:36](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.bf86h7v6rxkw)) ([00:19:04](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.3rz228g5g11p)). Atributos obrigatórios em excesso dificultam a evolução natural dos esquemas, levando Victor Valar a realizar uma varredura em todos os esquemas cadastrados para remover a obrigatoriedade dos campos \`environment\` e \`category\`. Respondendo a uma dúvida de Matheus Lima sobre o campo \`environment\` — que consta nos esquemas mas não é necessário —, Victor Valar explicou que, como a propriedade \`additional properties\` define o comportamento para campos extras e o campo foi removido da lista de exigências (\*requirements\*), o desenvolvedor pode simplesmente deixar de enviar o dado sem a necessidade de alterar o esquema novamente ([00:30:20](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.llpvej16naay)). Desse modo, apenas \`application\`, \`BU\` e \`journey\` permanecem formalmente definidos como o padrão mínimo inicial para o congelamento ([00:31:27](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.4vc7h8o81i9l)).
  - **Eventos Automáticos da Segment e a Infraestrutura Eventrack**: Charley Oliveira questionou a necessidade de registrar eventos nativos e automáticos do dispositivo fornecidos pela Segment (como \`application opened\`), cujos payloads os desenvolvedores não controlam diretamente, apontando que tais eventos constavam na lista de bloqueios. Victor Valar orientou que o desenvolvedor verifique a possibilidade de configuração e, caso persista o impasse, discuta o tema diretamente com ele para traçar um contorno operacional ([00:15:16](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.lnq2th23lfoh)). Adicionalmente, Fabricio D'Morison Da Silva Marinho confirmou que a esteira da \`eventrack\` (tanto via SDK quanto via API) continuará operando normalmente para aplicações de \*app\* e front-end, eliminando preocupações imediatas para o time de Charley Oliveira. A migração dos eventos de back-end da \`eventrack\` para a nova aplicação \`User Tracker\` ocorrerá em uma etapa posterior, formatada como um épico independente ([00:26:56](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.85voxp9ixh3o)).
  - **Motivações para a Criação e Arquitetura da User Tracker**: Fabricio D'Morison Da Silva Marinho detalhou os fundamentos arquiteturais da plataforma \`User Tracker\`, concebida para centralizar a ingestão de todos os eventos da Acreditas (front-end e back-end) através de um único ponto de entrada de API, eliminando a necessidade de os clientes interagirem diretamente com o Kafka. Atualmente, o Kafka gerencia eventos de sistema, mas passará a atuar como o barramento principal para eventos de usuário, assegurando a propriedade (\*ownership\*) e o armazenamento interno dos dados dentro da própria empresa ([00:28:10](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.jaxs5xr57joy)). Essa mudança mitiga o risco de dependência da Segment e soluciona uma limitação crítica: a impossibilidade atual de sincronizar o histórico de eventos da Segment com o Data Lake da AWS, uma vez que tais registros ficam retidos no GCP. Com a nova estrutura, a \`User Tracker\` direcionará os dados ao Kafka e este os consolidará no Lake em formato de tabela, facilitando o consumo pela equipe de analytics. Por fim, a API da \`User Tracker\` foi desenvolvida em Python para alinhar-se com as competências técnicas majoritárias do time de dados. Fabricio D'Morison Da Silva Marinho destacou que stacks baseadas em JavaScript, Java ou Kotlin inviabilizariam a sustentação do serviço pela equipe de dados caso ele ou Victor Valar estivessem ausentes por férias ou licença, enquanto Python garante que qualquer integrante da plataforma de dados possa realizar manutenções e evoluções no sistema ([00:29:12](https://docs.google.com/document/d/1B2mHJxKwMIYJk6-vzd_RR5CIlV__vCiYVcK67zItLok/edit?ouid=108913238464406425154#heading=h.ba9h2hit26fg)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=QW8BJBB3j41GDXAYDaHCDxIWOBABMgUIigIgABgFCA&detailLevel=longer&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 ago. 12, 2026

## **Bloqueio de Eventos CDP - Transcrição**

### **00:00:53**

  

**Andre Akira Kusaba:** Opa, boa tarde,

**Charley Oliveira:** Tá.

**Victor Valar:** Olá pessoal, tudo bem?

**Andre Akira Kusaba:** Opa, beleza.

**Charley Oliveira:** Fala aí, cara. Tranquilo.

**Carlos Gabriel Sluzala:** Опа.

**Victor Valar:** Certo.

**Fabricio D'Morison Da Silva Marinho:** É, boa tarde, Ne.

**Victor Valar:** Boa tarde, Vamos esperar mais um minutinho. No. Vamos, vamos começar então. Prazer, gente, para quem eu não conheço, meu nome é Victor, sou aqui de Le Engineering e atuo junto com o Fabrício, eh, na CDP. E a ideia do CO de hoje é explicar um pouquinho mais para vocês como vai funcionar o processo eh de governança de eventos na CDP a partir de 1 do10, que muda um pouco, né? Então no passado a gente não tinha eh nenhum tipo de validação de esquema relacionado aos eventos que são enviados para para segment. Então, as aplicações eram livres para enviar o o evento com payload e taxonomia da maneira com que elas queriam e o evento chegava nas sources em que eh vocês enviam. Eh, porém a gente vai mudar esse processo justamente para poder eh no futuro produzir uma taxonomia nova. E o primeiro passo para que isso aconteça é a gente parar de mandar eventos taxonomia antiga, né?

  
  

### **00:05:07**

  

**Victor Valar:** E como que a gente faz isso? Primeiro passo, congelando o esquema da maneira como que ele tá hoje. Então, eh, a gente criou, a gente, não, o Fabricio, criou um repositório um tempo atrás, repositório novo. Deixa eu compartilhar minha tela aqui. Eh, a gente tem esse repositório, não sei se todos conhecem, que é um repositório do CDP esquimas. é um repositório no qual eh vocês podem incluir os esquemas dos eventos em dias e um esquema. e ocorre uma validação desse desse desses esquemas com base nos metaquemas que estão cadastrados aqui no repositório no processo ali de CSD, mas vocês também podem fazer localmente aqui na documentação. Eh, a gente explica um pouco mais disso. Eh, também uma das coisas que a gente fez e a maneira recomendada que a gente traz para vocês cadastrarem novos esquemas é utilizando eh as skills de esquima que foram criadas aqui nesse repositóri. Então são três skills: skemafy. Skimafy.plan, skemafy. Apply. Eh, fazendo isso com o cloud, ele vai fazer uma validação de duplicações e eh smells, enfim. Então, a nossa recomendação é que vocês joguem o Ticket do Gira que da da solicitação que vocês receberam na no na skill de spec.

  
  

### **00:06:56**

  

**Victor Valar:** Eh, e aí cada skill vai gerar um artefato intermediário que é uso que a próxima usa como input. E aí vocês podem discutir ali com o Cludinho eh sobre os eventos que vocês querem inserir. É claro que ele não vai ser perfeito, mas é por isso que a gente tem o processo de revisão de PR depois, no qual eu e o Fabrício vamos atuar para eh para validar caso ainda tenha algum problema relacionado à modelagem dos eventos. Então, a partir de 1 do10, todos os eventos que chegam na Seg precisam estar cadastrados nesse repositório. Os eventos e propriedades dos eventos, né? Não apenas eventos de track, mas identify, page, screen, enfim, todos deles. Eh, caso o evento que vocês estão enviando para segmentole esses esquemas ou não esteja planejado, esses eventos vão ser bloqueados. E vocês podem se informar um pouco melhor sobre qual tipo de chamada bloqueia o quê, o que é omitido, o que é perdido. Essa documentação, isso tá lá na mensagem, posso mandar aqui de volta, mas eh recomendo a leitura, caso vocês queiram se aprofundar um pouco mais. Mas basicamente a gente tem dois tipos de situação. Ou o evento vai ser bloqueado e aí quando ele é bloqueado, o evento em si vai parar em uma sorce de quarentena.

  
  

### **00:08:13**

  

**Victor Valar:** Então, se a gente olhar aqui para segment, tem uma source chamada CDP quarenting zone. Então, todo evento bloqueado vem parar aqui. Ã, já os omitidos, ah, claro, quando ele vem parar aqui, a gente pode depois, se necessário, né, pensar em fazer algum tipo de reprocessamento, né, fazer uma modificação do que tá errado, enfim, e aí depois fazer um replay desses eventos e mandar pro para sa novamente. É, mas isso é como um último recurso assim, né? O ideal que vocês já mandem os eventos, façam o PR para abrir o para modificar o esquema antes, né? a gente não precise eh utilizar essa funcionalidade. Eh, porém existem chamadas que incorrem em perda de dados na qual o evento não vai parar na sorte de quarentena. E aí, esses são os omitidos que estão aqui. Tem alguns alertas eh específicos que você pode não ler depois, mas basicamente se você envia traços trades e eh propriedades que você não declarou, elas vão ser simplesmente emitidas e o dado vai ser perdido. Então, por isso que é bem importante, né, vocês aderirem ao esquema antes de de fazer o envio em produção, né? a gente tem ambiente de stage para vocês poderem testar, além de eh além de você poder fazer a avalidação na local, né, do dos esquemas.

  
  

### **00:09:36**

  

**Victor Valar:** Hã, a gente fez um trabalho de, para não impactar muito todo mundo nesse período de mudança, de entrar em todas as soces e adicionar no repositório de esquentos como eles estão hoje, porque a ideia principal é congelar o que a gente tem hoje. E aí depois, em um segundo momento, a gente vai pensar em, ah, beleza, essas propriedades aqui ninguém usa ou esse evento aqui tá numa taxonomia que a gente não gosta, a gente vai mudar a taxonomia. em outro momento a gente vai pensar nisso. Nesse primeiro momento é mais paraa gente se adaptar a esse processo de declarar o esquema antes de começar a enviar evento. Por isso que a gente foi em todas as forces e a gente pegou todos os eventos e propriedades que lá estão hoje e trouxe para segment isso para eh para eventos, propriedades aceitáveis, né? Então existem alguns algum alguns algumas violações que são inaceitáveis que a gente manteve da maneira como estava. E aí por isso que a gente gerou dois relatórios. Então primeiro é esse relatório aqui no Dato Studio que vocês conseguem filtrar por, opa, achei tá pequeno aqui, né? você consegue filtrar por aplicação. Eh, nem todos os eventos enviam aplicação. Esse é um dos problemas justamente. Então, se a gente for ver, por exemplo, alguém tá esperando.

  
  

### **00:11:02**

  

**Victor Valar:** Deixa eu ver. já foi. Eh, vocês podem filtrar por aplicação, por nome de evento, enfim, tem vários filtros aqui. Então, por exemplo, todos os eventos de page view e screen view hoje eles não têm application nem bu em journey. Então, não, se a gente fosse ligar o bloqueio hoje, todos os eventos de PVW e screen seriam bloqueados, por exemplo. Então, por isso seria importante a gente começar a enviar essas propriedades obrigatórias. E onde é que tá definido esse esquema? Isso tá lá no repositório de esquemas. Se a gente for aqui em esquemas, a gente vai encontrar p view aqui, por exemplo. Vamos ver PV, né? E aqui a gente tem os campos obrigatórios. Aqui tem os campos declarados e para baixo vão ter os obrigatórios. Cadê? Ok. programas obrigatórios, BU, application e journey. Esse relatório aqui, ele é apenas de violação de esquema. E aí tem aqui a explicação de qual foi o campo, qual foi a violação específica. Eh, tem um outro relatório que a gente fez no sheets, que é esse aqui, que é de eventos não planejados. Então, os eventos não planejados não aparecem naquele relatório lá, beleza?

  
  

### **00:12:23**

  

**Victor Valar:** Só aparece os que os os esquemas que são violados, né? é um tipo errado, propriedade obrigatória que tá faltando, né? Eh, quando o evento não é declarado, ele não aparece lá. Quando o evento não é declarado, no futuro, ele vai aparecer lá naquela source de quarentena. Opa, não é segment, essa aqui. E aí, quando essa sorte começar a receber informação, a gente vai fazer um relatório eh parecido com esse aqui, no qual vocês vão poder eh ter uma visão mais facilitada de quais eventos estão sendo bloqueados, mas por enquanto a gente pode usar esses sheets mesmo para esses eventos não planejados. Daí aqui são coisas que a gente deixou que estão claramente erradas, né? Então, por exemplo, você tem várias propriedades que vão que parece uma lista, né? não é de zero a 0 a 9 ou 07. No caso, nós temos várias propriedades eh alinhadas que tem eh o dólar sign aqui. Então, eh são propriedades que realmente parece que tem algum erro na implementação do envio, por isso que a gente manteve aqui e e ela continua como não planejado, né? Então, ou seja, quando a gente começar a ligar e os eventos a bloqueio de eventos, todos esses eventos aqui vão ser bloqueados.

  
  

### **00:13:35**

  

**Victor Valar:** Por isso é importante parar de enviar essas propriedades. Eh, ou se essa informação aqui, MPL, replayed, por exemplo, foi importante, precisaria incluir essa propriedade nos esquemas dos eventos relevantes e corrigir aqui o envio, né, na no enviar com sifrão na frente. Eh, na segment a gente tem também uma outra source na qual aparecem as violações. Então vou mostrar aqui para vocês essa esquema violations. Então toda a violação em todas as sources chega nessa so aqui como um evento violation generated. E aí a gente consegue ter mais informações aqui de qual foi esse evento. Eh, não tem aqui o payload do evento, né? Então, justamente por isso. Sim, Fabi, tem tem um grupo e eu também postei no Prodtec. Eu vou mandar, eu vou te incluir no grupo, se você não tiver ainda, né, para você poder acessar todos esses links. Eh, como não tem aqui o payload do evento, né, tem o MG de ID, por isso que a gente fez esse esse relatório. Então, tem um processo aqui que acontece por trás para juntar eh a informação, por exemplo, de application, que é o mais importante, né? eh com eh com o restante do dos dados de violação. Ah, bom, então, uma vez que a gente liga então esse bloqueio, os eventos que violam o esquema aí, que não estão planejados, passam a entrar na sorte de violação e na sorce de eh de quarentena,

  
  

### **00:15:16**

  

**Victor Valar:** caso seja um bloqueio de evento, né? essas duas paraa de bloqueio, a gente consegue fazer o reprocessamento. Eh, é possível, não é recomendado, mas se acontecer a gente consegue manejar. H mais eventos, mais propriedades e traíces de identify que são omitidos, né? E aí vocês podem referenciar essa tabela, essa tabela aqui. Esses dados vão ser perdidos, por isso que é bem importante tomar esse cuidado eh de na hora de enviar, né, o evento em produção. Dúvidas?

**Charley Oliveira:** esses eventos que são automático ali, tipo application opened e etc da da segment,

**Victor Valar:** Você

**Charley Oliveira:** a gente vai precisar cadastrar lá no no CDP esquima, porque hoje parece que tá lá na lista, né, de bloqueados, mas a gente não tem controle sobre eles.

**Victor Valar:** não consegue editar nenhum load deles.

**Charley Oliveira:** Eu nunca tentei. É uma flag lá, habilitar, tipo, eventos do device, né? Mas eu posso dar uma olhada na documentação se tem como trocar isso.

**Victor Valar:** É, a gente tem hoje apenas três campos obrigatórios, né, que é a aplicação, Abu e a jornada. Então você pode fazer essa verificação e aí se não der certo mesmo a gente pode conversar depois e tentar achar uma forma de contornar.

  
  

### **00:16:51**

  

**Charley Oliveira:** Beleza.

**Victor Valar:** Maravilha. Fabrício, quer colocar algum ponto?

**Fabiana Mendes (Fabi):** Não,

**Fabricio D'Morison Da Silva Marinho:** Hum.

**Fabiana Mendes (Fabi):** pode falar, Fabrício.

**Fabricio D'Morison Da Silva Marinho:** Não, eu não entendi. Vá, tu falou Fabiana ou Fabrício?

**Victor Valar:** Fabríci

**Fabricio D'Morison Da Silva Marinho:** Ah, tá. Me confundi um pouco. Então, gente, eh, que eu colocaria eh que no meu caso, eu não tenho dúvidas, né? Mas eu colocaria a seguinte coisa. Eh, isso aqui é importante até e todas as dúvidas são válidas. Então, a gente queria muito receber dúvidas,

**Victor Valar:** Oi,

**Fabricio D'Morison Da Silva Marinho:** pois esse é o momento que a gente passa daquele cenário em que a CDP cresceu descontroladamente, onde os times criavam eventos eh descontroladamente dentro da CDP e criamos um pequeno legado maldito, difícil de lidar. E hoje a gente vai mudar isso para um cenário onde a gente passa a bloquear, né, no sentido de não eh vai mais realmente Вот.

  
  

### **00:17:59**

  

**Fabricio D'Morison Da Silva Marinho:** chegar eventos não planejados, propriedades não planejadas, eventos duplicados, propriedades duplicadas. E existem uma diversidade grande de eventos que hoje ainda cometem esse tipo de violação, né? Por exemplo, ah, um evento de lead não envia o lead ID, não faz sentido isso. Temos eventos eh disparados por diferentes aplicações, o mesmo evento, né? e mas que dispara a eh colunas com tipos diferentes. Às vezes tem um valor monetário que vem como número. Essa mesma coluna com o mesmo nome às vezes vem como string. E no final das contas isso vai parar em um banco de dados. Mas não tem como uma coluna fisicamente manter dois tipos diferentes. Ela ser string e inteiro ao mesmo tempo, string e double. Então, existe algumas violações como essas que a gente, mesmo querendo ser permissivo nesse momento de congelamento, a gente não consegue ser permissivo.

  
  

### **00:19:04**

  

**Fabricio D'Morison Da Silva Marinho:** Então, esses cenários mais do tipo não há o que fazer do nosso lado precisariam ser consertados até o dia 1eo de outubro. E o Valar ele tem aí uma lista de violações que realmente a gente não consegue aceitar. Muito cenário a gente aceitou, tipo, ah, sei lá, o nome desse campo tá feio, mas tudo bem, eu consigo ser permissível porque eu não quero refazer uma taxonomia agora, eu quero apenas congelar, fechar essa sangria para depois a gente pensar em uma taxonomia mais interessante, né? Eventualmente já recebi várias reclamações que a taxonomia da CDP não é consistente e que ela é complicada, né? E é justamente esse tipo de coisa que a gente quer resolver, né? até tem uma iniciativa agora em Autoe que o Aurélio tava encabeçando sobre criar uma nova esteira para Autoe tamb que cria padrões de eventos para as aplicações e consequentemente cria padrões de eventos pra gente também. E eh é uma demonstração do caminho que a gente quer tomar, né?

  
  

### **00:20:06**

  

**Fabricio D'Morison Da Silva Marinho:** Ah, tem um comparativo que eu gosto muito de trazer eh sobre as plataformas de eventos da Acreditas. Eu vou mudar um pouquinho eh o o assunto, né? Eu acho, quer dizer, melhor nem continuar na sessão, tá? Melhor perguntar para vocês. Primeiro, para finalizar esse essa questão de eventos bloqueados e eu posso descobrir ali no dia primeiro de outubro que eu tô enviando um evento que é importante e possa ser bloqueado. Se causa algum tipo de preocupação de vocês, vocês conseguem eh ver entrando no backlog de vocês até o dia primeiro, uma revisão dos eventos ali junto com Valar. É, por isso que a gente tá trazendo um pouco antes, né, para dar tempo para os times poderem incluir uma atividade em backlog. O que que vocês acham disso? Tá tudo bem?

**Leonardo Cruz:** M.

**Fabricio D'Morison Da Silva Marinho:** Vou considerar que tá OK para todo mundo, que o tempo é suficiente, né? Que a gente pode chegar dia primeiro bloquear.

  
  

### **00:21:05**

  

**Fabricio D'Morison Da Silva Marinho:** É tranquilo isso para

**Leonardo Cruz:** Agora aparece,

**Fabricio D'Morison Da Silva Marinho:** vocês?

**Leonardo Cruz:** Fabrício, mas a gente vai precisar avaliar. Só ali no que o Valar mostrou, eu vi que tem bastante coisa de acquisition ali, tanto acquisition quanto app.

**Fabricio D'Morison Da Silva Marinho:** Uhum.

**Leonardo Cruz:** Eh, vou ver vou ver com time, mas assim, a data é dia primeiro. Se a data é dia primeiro,

**Fabricio D'Morison Da Silva Marinho:** Mhm.

**Leonardo Cruz:** a gente vai ter que trabalhar para dia primeiro conseguir ter normalizado pelo menos os eventos

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Leonardo Cruz:** mais importantes pra gente, né? Então acho que assim os o tanto Carlos quanto Sharley se quiserem complementar, mas entendo que é isso, a gente tem que agora achar uma forma de fazer os ajustes necessários para esse novo momento.

**Charley Oliveira:** Boa. E se tiver algo muito crítico que a gente deixou passar,

**Fabricio D'Morison Da Silva Marinho:** Legal.

**Charley Oliveira:** tipo, vocês vão abrir ticket pra gente ou vai acontecer algum inersce para resolver esse caso?

**Fabricio D'Morison Da Silva Marinho:** Olha, diversas possibilidades, né? A gente até pensou em, já que a gente tá nessa vibe de IA, eh, fazer algum tipo de pipeline para verificar os repositórios GitHub para eh verificar essas inconsistências, né?

  
  

### **00:22:18**

  

**Fabricio D'Morison Da Silva Marinho:** Só que eh eu não lembro da gente ter realmente concordado em backlog aqui dentro da plataforma que nós iríamos ter essa atividade. Vá, eh, vá lá, tu lembra de algo assim desse último mês?

**Victor Valar:** É, a gente decidiu em não fazer isso, né?

**Fabricio D'Morison Da Silva Marinho:** Aham.

**Victor Valar:** deu em nesse primeiro momento não fazer isso, mas a gente pode conversar,

**Fabricio D'Morison Da Silva Marinho:** Tá.

**Victor Valar:** Charley, se for algo muito essencial, vocês realmente tiverem eh eh enfim,

**Charley Oliveira:** Não, boa.

**Victor Valar:** pode passar

**Charley Oliveira:** Eu digo mais algo crítico, sabe? Que vocês estão buscando aí.

**Fabricio D'Morison Da Silva Marinho:** Hum.

**Charley Oliveira:** Pare de aparecer porque começou bloqueado,

**Fabricio D'Morison Da Silva Marinho:** Uhum.

**Charley Oliveira:** entendeu? Aí comece a atrapalhar o lado de vocês.

**Fabricio D'Morison Da Silva Marinho:** Uhum. Uhum. Bacana. É, então eu diria que por enquanto vai de um meio mais de uma forma mais tradicional mesmo, né?

  
  

### **00:23:04**

  

**Fabricio D'Morison Da Silva Marinho:** Essa ideia da IA a gente começou a conversar, mas eu realmente não lembrava da gente ter decidido começar a implementar isso, sabe? Mas em algum momento vai rumar para esse tipo de coisa. a gente começar a fazer nessócio, que às vezes os times não têm tempo de fazer isso, mas eh enfim, né? Por enquanto vai ser mais tradicional. Hã, pode falar, Fabiana,

**Fabiana Mendes (Fabi):** Eh,

**Fabricio D'Morison Da Silva Marinho:** né?

**Fabiana Mendes (Fabi):** nesse caso que, por exemplo, eu sei que no leit é é o mesmo leitform para várias BUs, né?

**Fabricio D'Morison Da Silva Marinho:** Uhum.

**Fabiana Mendes (Fabi):** Eh, e lá a gente tem também um script que ele é inserido lá na raiz e a gente ainda não

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Fabiana Mendes (Fabi):** tem nem acesso a, por exemplo, journey, porque insurance a gente tem mais de um tipo de journey e isso é definido pelo flagsmit que é carregado depois do carregamento de script. Então assim, Quem que a gente pode procurar nesse caso, porque com certeza vai ter dúvida ali.

  
  

### **00:24:04**

  

**Fabiana Mendes (Fabi):** Não sei como que a gente vai fazer para adequar, porque automático, a gente não tem controle sobre esses eventos de page view e com certeza eles não estão adequados porque ele é um page viw

**Victor Valar:** อ

**Fabiana Mendes (Fabi):** cruzão, ele não tem nada de propriedade. Quem que a gente procura para ajudar a gente?

**Fabricio D'Morison Da Silva Marinho:** Uhum.

**Fabiana Mendes (Fabi):** Quem que fica responsável, né, digamos assim?

**Fabricio D'Morison Da Silva Marinho:** Uhum. Tá. Eu acho que nesse momento para revisar possíveis inconsistências ou preocupações com os eventos, vocês podem procurar o Valá, né, que e a pessoa que fez o review de todos esses campos e de todas essas violações. Inclusive, eh, a gente tentou nessa, nessa vibe de ser permissivo, né, eh, tentar não implicar com violações que não precisávamos nesse mesmo momento para tentar diminuir as violações só porque realmente é precível, né? No caso do Payville, eh, eu tendo a achar que não teria, não sei se o Valor concorda comigo, mas eu tendo a achar que não vamos ter tantos problemas, porque todos os campos do Pedville, exceto name, são opcionais, né?

  
  

### **00:25:08**

  

**Fabricio D'Morison Da Silva Marinho:** Mas eh vai lá, a gente conversou sobre utilizar esse momento como uma oportunidade para receber campos novos no Pedvillew, não era tipo BU application, mas a gente também conversou que como nesse momento não é nosso objetivo definir uma nova taxonomia e sim só parar a sangria, talvez a gente pudesse ser mais flexível com isso, não é?

**Victor Valar:** Podemos ser mais flexíveis com isso. Sim. Se for impossível de de preencher essas informações,

**Fabricio D'Morison Da Silva Marinho:** Uhum.

**Victor Valar:** a gente pode pensar

**Fabricio D'Morison Da Silva Marinho:** Sim. Então eu diria que em relação ao Pedville,

**Victor Valar:** sim.

**Fabricio D'Morison Da Silva Marinho:** novos campos de PEDV, porque a gente entra, sai dessa questão de parassengria para entrar numa questão mais de taxonomia, que não é tanto o nosso objetivo agora, mas se for possível criar os novos campos do PDV, não for um grande esforço, seria muito bem-vindo, né? Mas no geral, eh, eu acho que o grande problema de esquemas está mais nos eventos de track, né, Vá, que aí tem muita propriedade customizada e tal,

**Victor Valar:** Isso.

  
  

### **00:26:04**

  

**Fabricio D'Morison Da Silva Marinho:** mas o Pedb acho que vai ser mais

**Victor Valar:** Campos com diferente. É o o pior é o é o campo com tipo diferente,

**Fabricio D'Morison Da Silva Marinho:** tranquilo.

**Victor Valar:** né? Essa é a pior violação que a gente pode ter.

**Fabricio D'Morison Da Silva Marinho:** É que aí eu não consigo nem guardar isso. Só para vocês ter uma noção, quando vem esse eh dois campos com o mesmo nome, mas tipos diferentes, a segment como plataforma, ela até aceita, mas quando ela salva, ela escreve no histórico de eventos, ela perde o dado porque eh às vezes a coluna tá declarada como inteiro, mas o campo chegou como string e ela só coloca um nulo e o dado o dado se perde, né? Do ponto de vista de qualidade de dados, isso é muito ruim. Ela não quebra, mas ela perde o dado. E aí depois, né, quem quiser usar o dado vai cobrar a gente porque o dado tá se perdendo e aí a gente vai acabar chegando nas aplicações de qualquer forma para consertar isso. Mas tá, sobre o Pedbora colocar assim, se for possível, né, o nice to have, for possível colocar os atributos, a gente agradece muito, mas se isso for gerar muito trabalho nesse momento, melhor não.

  
  

### **00:26:56**

  

**Fabricio D'Morison Da Silva Marinho:** A gente pode ser flexível. Responde sobre o PED. viu isso? Então é

**Victor Valar:** Maravilha. Mais alguma dúvida, pessoal?

**Fabricio D'Morison Da Silva Marinho:** event continua, né? Ah, esse é até um assunto um pouco diferente, porque a gente criou uma outra aplicação chamada Userracker para receber os eventos e hoje a eventra. Em algum momento a gente também vai conversar sobre migrar os eventos de backend para user track. Apesar da user track também ter sido concebida para eventos de front end, eu diria que na próxima etapa onde a gente vai migrar evento, a gente não vai abranger front end, vai ser só back end mesmo. O problema dos frontends é que isso envolve mais coisa, né? Envolve SDK, envolve cliente de browser, cliente de app, vai um pouco mais longe, né? Mas no caso do backend, a gente consegue eh dos eventos de backend que passa pela eventack é um pouco mais fácil.

  
  

### **00:28:10**

  

**Fabricio D'Morison Da Silva Marinho:** Então, Charley, em termos de app e frontend, não precisa se preocupar, vent continua, tanto SDK quanto a API por enquanto, né? A migração para user track vai ser uma outra um outro épico, né? mais pra frente. É isso. Mas até já que a gente entrou nesse assunto, só para comentar, o objetivo da user track é uma ideia de que a gente consiga centralizar a ingestão de todos os eventos da Acreditas, seja de front end, seja de back end, passando por um único ponto de entrada, eh, em termos de API mesmo, sabe? Nem precisa saber que existe um K ficar por trás. E vai existir um KFC por trás, porque eh ele vai ser o nosso grande buzz de eventos para a plataforma de eventos de usuário também. Hoje a gente usa o CFCA para eventos de sistema, mas ele vai ser usado para plataforma de evento de usuário também, de maneira que esses eventos fiquem dentro da Acredit, né? Eu penso que ela como empresa, ela tem maturidade suficiente para manter a ownership dos próprios eventos, o storage dos próprios eventos, porque tudo isso tá lá na segment.

  
  

### **00:29:12**

  

**Fabricio D'Morison Da Silva Marinho:** Se um dia a segment sumir, explodir, a gente decidir trocar, vai ser um grande problema. E hoje a gente também tem um problema eh na segment que a gente não consegue sincronizar os eventos dela com Lake da WS. O histórico de eventos fica no GCP. Então, quando a gente recebe esses eventos ali pela user track, a user track repassa pro Casca, do Casca vai pro Lake, isso vai trazer uma série de de facilidades pra gente, especialmente pra galera que trabalha com analytics e precisa desses eventos em formato de tabela ali no Lake. Então, só para aproveitar o assunto para dizer qual foi a grande motivação de montar user track. E também, né, ela foi desenvolvida ali com uma linguagem diferente que tá mais dentro das skills do time de dados, né? atividade trabalhar com Python e a CPI foi desenvolvida com Python e não com JavaScript, né? Porque enfim, né? É uma skill mais é uma skill que digamos que hoje ã, sei lá, eu fique doente, saia de férias, alguma coisa aconteça comigo ou com Valar, mas a gente pode pegar qualquer outra pessoa da plataforma de dados que sabe trabalhar muito bem com Python, ela vai saber manter e evoluir essa API.

  
  

### **00:30:20**

  

**Fabricio D'Morison Da Silva Marinho:** Se a gente pega uma linguagem muito alienígena, a destaque que o time aqui é o eh costuma trabalhar comprando JavaScript, Java ou mesmo Cotlin, a galera não vai saber manter isso. Então a gente fez realmente isso daí para facilitar aqui o trabalho do time de dados. Enfim, diversos motivos. É isso. Voltando pro assunto aí, vá lá, quer pegar de volta.

**Victor Valar:** Boa. Opa, pode falar, Mateus.

**Matheus Lima:** Rapidinho, só uma dúvida. Eu lembro que a gente até conversou, tem aquela parte do environment que não é necessário, mas ele tá dentro do esquema. Se a gente só não enviar o evento vai continuar ou a gente precisa remover do esquema

**Victor Valar:** Depende como você declarou o esquema.

**Matheus Lima:** também o requirement,

**Victor Valar:** Então, o esquema tem uma propriedade chamada additional properties e se

**Matheus Lima:** né?

**Victor Valar:** você mandar ela como como falso, eh, você pode mandar propriedades adicionais ou quer dizer deixar de mandar. Eh, desculpa, ela não tá como obrigatório, no caso, esse esse é outro caso de prcy. Como ela não tá mais como obrigatório, eu fiz o trabalho de em todos os esquemas e remover, você pode só deixar de mandar, tá?

  
  

### **00:31:27**

  

**Matheus Lima:** Tá combinado.

**Victor Valar:** Então, eu fui em todos os esquemas, editei todos eles, removi environment e category como pras obrigatórias. Eh, então você pode só parar de

**Fabricio D'Morison Da Silva Marinho:** É, até nessa nossa eh vibe de ser permissivo,

**Victor Valar:** mandar

**Fabricio D'Morison Da Silva Marinho:** a eh e Como também o legado é grande, muitos atributos a gente não realmente sabe se eles eram obrigatórios, né? E atributos obrigatórios dificultam um pouco eh evoluções de esquema, né? Então, a gente optou por optou está optando por colocar vários campos como opcionais justamente para facilitar isso,

**Victor Valar:** exato.

**Fabricio D'Morison Da Silva Marinho:** né?

**Victor Valar:** Nesse primeiro momento a gente manteve só eh application BU Journing como obrigatórios, mas como a gente comentou aqui, talvez por conta do Page viw a gente precise flexibilizar um pouco, mas a gente acho que dev tentar pelo menos caso seja impossível mesmo,

**Fabricio D'Morison Da Silva Marinho:** Что?

**Victor Valar:** a gente pode conversar mais próximo da data aí eh de data dos bloqueios. Eh, mas a ideia é justamente essa, reduzir essas propiedades obrigatórias para para poder abranger mais eh mais eventos nesse

  
  

### **00:32:34**

  

**Fabricio D'Morison Da Silva Marinho:** Uhum. Vai lá.

**Victor Valar:** congelamento.

**Fabricio D'Morison Da Silva Marinho:** E eu vou te fazer uma pergunta da lista de violações que a gente deu pro pros times, especialistas de aquis. Eh, ainda existe alguma violação que a gente poderia ser permissivo ou todas realmente não tem como negociar?

**Victor Valar:** É, não, todas que estão ali são ou tipo diferente e ou a maioria vai

**Fabricio D'Morison Da Silva Marinho:** Угу.

**Victor Valar:** aparecer que é required, né? E aímente o a maior volume vai tá eh no Page Viw, né? Então esse esse esse ponto a gente já comentou.

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Victor Valar:** Eh, e aí as outras são coisas que realmente estão claramente erradas, né? Como, por exemplo,

**Fabricio D'Morison Da Silva Marinho:** Угу.

**Victor Valar:** essas aqui com propriedades numéricas, enfim, com cifrão aqui no meio. Então essas que sobraram são essas mesmo,

**Fabricio D'Morison Da Silva Marinho:** Beleza.

**Victor Valar:** né? Eh, tem umas outras aqui para cima que a gente pode talvez até conversar,

  
  

### **00:33:25**

  

**Fabricio D'Morison Da Silva Marinho:** Угуm.

**Victor Valar:** mas veja, o esquema foi declarado de uma com uma com um nome e aí o evento outro. Essas que são as rai aqui, né? Aí pode até ser permissível, mas a questão é que fica bem estranho, né? Eu acho que dado que a gente conversou poderia ser possível, mas idealmente eh deveria ser consertado ou mudar o esquema. Esse é esse é um ponto, né, gente? Vocês podem tem duas opções,

**Fabricio D'Morison Da Silva Marinho:** Mhm.

**Victor Valar:** né? Ou ou eh ou vocês ajustam o evento ou vocês ajustam o esquema lá no repositório. Essas são as duas possibilidades. Não necessariamente você precisa parar eh ajustar o evento, é, desculpa, ajustar o envio. Eh, abre um PR lá no esquemas e a gente conversa.

**Fabricio D'Morison Da Silva Marinho:** Beleza. Eu acho que por enquanto é isso, né?

**Victor Valar:** Acho que por enquanto é isso. Sobrou um tempo aí para pegar um café. Qualquer dúvida, a gente mandem no grupo lá de temporário. Eh, se alguém não tiver no grupo, pode me chamar que eu adiciono. Eh, lá tem todos os links dos relatórios, das sources e da documentação no CFES. E não hesitem em me chamar caso tenha alguma dúvida. É isso, gente.

**Carlos Gabriel Sluzala:** Valeu,

**Fabricio D'Morison Da Silva Marinho:** Valeu. Ciao.

**Charley Oliveira:** Alo.

**Fabricio D'Morison Da Silva Marinho:** Não.

  
  

### **A transcrição foi encerrada após 00:35:07**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
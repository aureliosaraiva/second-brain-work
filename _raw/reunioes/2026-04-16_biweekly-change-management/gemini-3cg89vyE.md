# ð Observações  

 abr. 16, 2026

## Biweekly - \[Change Management\]

convidado [Julia Campos Torres Lage](mailto:julia.lage@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Matheus Albarello](mailto:matheus.albarello@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Ariel Kauan](mailto:ariel.souza@creditas.com) [Rodrigo Silva De Carvalho](mailto:rodrigo.carvalho1@creditas.com) [Maiara Silva De Oliveira](mailto:maiara.oliveira@creditas.com) [Michele Santos Takagaki](mailto:michele.takagaki@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br) [~~Rafael Leonardo~~](mailto:rafael.leonardo@creditas.com.br) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br) [~~Idamar Bochnia~~](mailto:idamar.bochnia@creditas.com)

Anexos [Biweekly - \[Change Management\]](https://calendar.google.com/calendar/event?eid=NjZmYmYwc2Q2c2kwOXM2aXE1dGw4cTdwOGVfMjAyNjA0MTZUMjAzMDAwWiByb2RyaWdvLmNhcnZhbGhvMUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?usp=drive_web&tab=t.xobk0q2x7ta1) 

  
  

### Resumo

O fluxo de mudanças proposto integra 3 novas etapas, com a necessidade de criar um formulário de requisição de mudança no Jira para padronizar informações.  
  
**Aprovação de Fluxo e SCD**  
O fluxo atualizado de mudanças precisa de 2 aprovações principais: a gerencial, para impacto no negócio, e a técnica, via GitHub, com padrões SCD para garantir aprovação de um sênior, conforme requisitado pelo Banco Central.  
  
**Padronização de Formulário de Mudança**  
Foi decidido criar um formulário de "Requisição de mudança" no Jira para padronizar o pipeline de aprovação e coletar o link do Pull Request (PR) gerado no início do processo. Este novo formulário deve ser o mais simples possível, capturando descrição e aprovadores.  
  
**Bloqueio de Merge no GitHub**  
O principal obstáculo é garantir que o merge no GitHub só ocorra após a aprovação da task no Jira pelo gestor. A solução potencial requer um alinhamento com o time Foundation para tentar bloquear a aprovação do PR até que a aprovação do Jira seja concluída.

  
  

### Próximas etapas

  - \[Julia Campos Torres Lage\] Atualizar Fluxo: Incluir etapa de preenchimento do formulário de mudança no Jira pelo time de Engenharia.
  - \[Julia Campos Torres Lage\] Agendar Reunião: Tentar agendar uma reunião com o time de Foundation (4ª ou 5ª feira) para discutir e resolver o gap de dependência da aprovação de PR do GitHub e do ticket do Jira.
  - \[Julia Campos Torres Lage\] Adicionar Rollback: Acrescentar visualmente a parte do fluxo de Rollback (reversão) no diagrama de mudanças.
  - \[Julia Campos Torres Lage\] Mapear Atividades: Analisar a documentação do Banco Central para mapear as microatividades necessárias para as Frentes 1, 2 e 3.

  
  

### Detalhes

  - **Discussão Inicial sobre Participação e Fluxo de Trabalho**: A reunião começou com uma breve checagem sobre a presença dos participantes e a decisão de iniciar, mesmo com a possível ausência de uma pessoa ([00:00:00](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.byu7m4z3aivo)). Foi feito um breve resumo das necessidades levantadas na reunião anterior, focando em duas aprovações principais: uma aprovação de gestão para analisar o impacto no negócio e uma segunda aprovação técnica no GitHub para análise de código e estrutura ([00:02:08](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.kcyuvrwugt24)).
  - **Ajustes Propostos ao Fluxo de Mudanças**: Foi apresentado um fluxo atualizado que incorpora três novas etapas principais: o preenchimento de informações por parte da engenharia em uma \*task\* no \*board\* de engenharia, uma automação no Jira para encaminhar essa \*task\* para aprovação de impacto no negócio, e, após a aprovação, a abertura do \*Pull Request\* (PR) no GitHub ([00:03:41](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.iyk4ahdnxj8v)). Foi notado que a aprovação do PR já existe, mas o padrão para SCD (Sistema de Compensação e Liquidação) precisa ser redefinido para garantir que todas as mudanças SCD tenham aprovação de, no mínimo, uma pessoa sênior ou especialista, conforme prometido ao Banco Central ([00:05:08](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.9kx25buq0r3g)).
  - **Questão da Evidência do Artefato e Aprovação de Gerência**: Rodrigo Silva De Carvalho sugeriu que o registro da requisição de mudança já devesse incluir o PR gerado, de forma que a aprovação da gerência já pudesse validar o artefato que está sendo enviado para Produção (PRD) ([00:06:22](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.9p5iw01f3xye)). Embora a aprovação final do PR não deva ser do gerente, ter o link do PR no ticket de mudança facilitaria a aprovação do gestor focada no impacto de negócio ([00:07:33](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.zbyz0lla7wbu)).
  - **Desafio da Padronização de Formulários no Jira**: A equipe discutiu se seria possível tornar o campo de link do GitHub obrigatório no início do fluxo; entretanto, Ariel Kauan apontou que, como diferentes times usam diferentes estilos de tickets e não há um tipo de item "Mudança" padronizado, exigir um campo obrigatório seria muito complexo ([00:08:27](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.11zwcw3owhxf)). Rodrigo Silva De Carvalho esclareceu que sua ideia era criar um novo formulário específico no Jira chamado "Requisição de mudança" para garantir esse novo \*pipeline\* de aprovação ([00:10:50](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.9xbskpyqemiy)).
  - **Necessidade de Criar uma Nova Etapa de "Formulário de Mudança"**: Foi reconhecido que o fluxo precisará incluir a criação de um formulário de mudança separado, preenchido pelo desenvolvedor, além da \*task\* de \*board\* puramente funcional ([00:11:57](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.fba74wycurkk)). Essa nova etapa, que exige um projeto específico para gestão de mudanças e problemas, visa padronizar a informação e é vista como crucial para o funcionamento do fluxo ([00:12:51](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.aor3bh7lnj4g)).
  - **Ajustes para Simplificar o Novo Formulário e o Fluxo de Integração**: Foi acordado que o novo formulário de mudança deve ser o mais simples possível, incluindo apenas uma descrição, os aprovadores e o link para o artefato no PRD ([00:13:46](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.fb1an5pz1jus)). Eles concordaram que, com a nova etapa, a automação que hoje cria um ticket automático no Jira no final do processo (no fechamento do PR no GitHub) pode ser removida ou desativada, pois as informações essenciais serão capturadas no início ([00:15:55](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.vnreuwuzjwgz)).
  - **O Gap de Bloqueio do Merge no GitHub**: O principal obstáculo identificado é a necessidade de garantir que o \*merge\* no GitHub só ocorra após a aprovação da \*task\* no Jira pelo gestor ([00:18:56](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.iqdznjuxt3do)). A equipe, incluindo Ariel Kauan, não soube como travar o PR no GitHub dependendo da aprovação do Jira ([00:20:17](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.a1j2bznd7p67)). A potencial solução seria puxar um alinhamento com o time de Foundation para descobrir se é possível bloquear a aprovação dos times no GitHub e torná-la dependente do Jira, transformando a segunda aprovação técnica em uma aprovação no Jira que valida o PR ([00:22:18](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.ocrkaf4yy2yx)).
  - **Próximos Passos e Agenda para a Próxima Reunião**: Julia Campos Torres Lage se comprometeu a tentar agendar uma reunião com o time de Foundation nos próximos 15 dias, incluindo Rodrigo Silva De Carvalho e Ariel Kauan, para resolver o \*gap\* do bloqueio e fechar o fluxo ([00:23:28](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.4c4pkj92vwy)). Adicionalmente, Rodrigo Silva De Carvalho mencionou que é urgente começar a reportar as evoluções prometidas ao Banco Central ([00:24:52](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.65lxtqj5zrab)).
  - **Considerações Adicionais sobre Fluxo e Prazos**: Rodrigo Silva De Carvalho enfatizou que o fluxo de \*rollback\* (reversão) também deve ser previsto e evidenciado no processo ([00:25:56](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.p2489pnor0qw)). A expectativa é que o fluxo esteja fechado até a próxima \*Biweekly\* (reunião quinzenal), com um acompanhamento semanal das atividades para cumprir os prazos de evolução, que são prioridade para todos ([00:26:57](https://docs.google.com/document/d/1bhTobzFONCANC4PNq8AFuxfsCS4_n0ibqbb3cg89vyE/edit?ouid=108913238464406425154#heading=h.938c3de35bzs)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=ywSIgmYCviJn_jWBvUq5DxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 16 de abr. de 2026

## Biweekly - \[Change Management\] - Transcrição

### 00:00:00

   
**Rodrigo Silva De Carvalho:** Olá,  
**Julia Campos Torres Lage:** E Rodrigo, boa tarde. Tudo bem?  
**Rodrigo Silva De Carvalho:** esperando alguém entrar aqui para ver se ia rolar, porque eu não sabia se você tava por aqui, porque é Ah,  
**Julia Campos Torres Lage:** Não, dessa vez eu não vi não.  
**Rodrigo Silva De Carvalho:** entendi.  
**Julia Campos Torres Lage:** Eu acho que a não deve conseguir entrar não, porque  
**Rodrigo Silva De Carvalho:** É, ela tava aqui, mas eu acho que foi.  
**Julia Campos Torres Lage:** ela me mandou mensagem, mas eu acho que ela foi fazer alguma reunião e ela não respondeu.  
**Rodrigo Silva De Carvalho:** Entendi. Acho que se a gente quiser quiser começar aqui,  
**Julia Campos Torres Lage:** Não sei se você quer.  
**Rodrigo Silva De Carvalho:** podemos começar.  
**Julia Campos Torres Lage:** É bom.  
**Rodrigo Silva De Carvalho:** Dá uma passada  
**Julia Campos Torres Lage:** Eh, deixa eu compartilhar  
**Rodrigo Silva De Carvalho:** no  
**Julia Campos Torres Lage:** aqui. Eliel,  
**Ariel Kauan:** Oi, boa tarde. M.  
**Rodrigo Silva De Carvalho:** Opa, boa tarde.  
**Julia Campos Torres Lage:** boa tarde. Deixa eu compartilhar minha tela aqui. E bora lá. Vocês estão vendo minha tela? Beleza. Eh, só recapitulando aqui, né? A gente começou há 15 dias atrás, aí você trouxe algumas outras necessidades dentro do fluxo, né?  
   
 

### 00:02:08

   
**Julia Campos Torres Lage:** eh, tanto na parte ali de uma aprovação mais voltada para uma visão do negócio, né, do impacto para o negócio, que seria uma aprovação da gestão. E aí a no seu caso, né, você analisaria a tese se tá tudo preenchido, qual que é o impacto do negócio, eh, é, de onde vem o objetivo daquela daquela tese, daquela mudança, enfim. E uma segunda aprovação ali, eh, no contexto de análise do código, né? Então, a gente teve uma aprovação dentro do GitHub que fosse de acordo eh para analisar se aquele código realmente tá, né, toda a estrutura que precisa em caso de mapeamento de alguma evidência e etc. Então, eh, que que eu fiz? Eu ajustei. Eh, aqui a gente já tinha, né, o fluxois, que é como funciona hoje de uma forma bem bem macro e resumida. E aqui eu acrescentei essas etapas que a gente discutiu eh na reunião da semana passada. Então, o que que foi acrescentado no fluxo, né, após eh hoje como funciona, né, o requisitante ele vai continuar, né, entendendo a necessidade ali de uma de um novo projeto, um novo produto, alteração, enfim, eh faz o levantamento ali das informações do projeto, eh, e a área, né, para para falar assim, ah, para engenharia, né, vamos precisar dessa demanda e aí eh, entra em contato com a engenharia para solicitar essa demanda aqui.  
   
 

### 00:03:41

   
**Julia Campos Torres Lage:** E são três etapas que hoje não acontece, não é definido dentro do fluxo, mas que a gente quer acrescentar, que seria o preenchimento por parte de engenharia das informações dentro dessa tesc, né, da tesquecem no board de engenharia, uma automação do giro para encaminhar essa tesque para uma aprovação e aí seria uma validação do negócio, né, do impacto para o negócio que a gente conversou. E e aí seria, por exemplo, uma aprovação do Rodrigo, eh, né, a automação envia para aprovação, o gestor ou ou como a gente definir faz essa essa aprovação e como depois de aprovado a tesque do gira, aí você a o time de engenharia realiza a abertura dentro do GitHub, a abertura do P request. Aí, nesse nessa primeira etapa acrescentaríamos esse fluxo de aprovação, tá? Se quiser perguntar agora, quiser perguntar no final, foi grande coisa, beleza? São esses três marcados em verde aqui. Depois da abertura da request dentro do GitHub, eh, surge um novo step que é de aprovação. Não é um novo step porque hoje as currquests já passam por aprovação. Só que o que eu acho que a gente tem que fazer eh redefinir como que vai ser definido essas eh essas aprovações.  
   
 

### 00:05:08

   
**Julia Campos Torres Lage:** Por quê? Hoje, por mais que a gente tenha na política uma regra de que a depender do tipo de mudança, ele encaminha, por exemplo, eh, se for uma não planejada, vai para um nicho X de pessoa, você precisa de uma aprovação, se for uma planejada, vai para tal. Enfim, tem uns nichos já definidos para planejada, não planejada emergencial. Eh, só que hoje é imputado isso dentro do GitHub, né? E pelo que eu li do documento que a gente enviou pro Banco Central, a ideia seria a gente definir que todas as mudanças que forem, aí a gente tá falando aqui especificamente SCD, toda mudança que for dentro do ambiente SCD, a gente ter uma aprovação ali no mínimo de uma pessoa sênor, seria ou teclad ou um especialista. Isso eu li dentro do documento que a gente enviou. E aí aqui eh eu coloquei em verde porque apesar de hoje já ter uma uma aprovação, não segue esse padrão que a gente prometeu ali para SCD, tá? Então aí eu acredito que dá para automatizar isso também, assim, definir algum grupo dentro do GitHub e o GitHub enviar para essa aprovação automática, que aí não dependeria, né, da da pessoa encaminhar manualmente.  
   
 

### 00:06:22

   
**Julia Campos Torres Lage:** E aí, beleza, aprovando, né, foi pra aprovação dessas pessoas desse nicho X, sendo aprovado, vai ser realizado o merge e aí tem a automação que roda do girink lá para poder registrar o automático, que até tem um trabalho por fora que o Adriel já tava olhando para essas tesques não ficarem no limbo também. Então a gente também tem uma forma de fechar essa essa tesque final lá. E é assim,  
**Rodrigo Silva De Carvalho:** Eh,  
**Julia Campos Torres Lage:** pode  
**Rodrigo Silva De Carvalho:** eu deixa eu só fazer uma pergunta. Eu só fazendo um exercício aqui com você,  
**Julia Campos Torres Lage:** falar.  
**Rodrigo Silva De Carvalho:** tá, Júlia? Acho que faria sentido a gente, não sei o quanto isso é viável, né? Mas na abertura do ticket, na o registro, né, da da mudança ali, ele já ter o PRD, esse PR aí, porque aí a aprovação da Gmude já caracteriza que tá tudo pronto.  
**Julia Campos Torres Lage:** Ah.  
**Rodrigo Silva De Carvalho:** É isso. Bom, tem o PR, claro que a aprovação do PR não vai ser do manager, né? No caso aqui, para mim não faz sentido eu aprovar esse PR e sim lá o o STF,  
**Julia Campos Torres Lage:** Aham.  
   
 

### 00:07:33

   
**Rodrigo Silva De Carvalho:** o principal, mas na registro da requisição já ter uma evidência de qual é o artefato que tá indo paraa  
**Julia Campos Torres Lage:** Sim,  
**Rodrigo Silva De Carvalho:** PRD e já ter o registro da PR,  
**Julia Campos Torres Lage:** entendi. Você fala, tá?  
**Rodrigo Silva De Carvalho:** entendeu?  
**Julia Campos Torres Lage:** Deixa eu só ver se eu eu entendi, mas deixa eu só mostrar para ver se é realmente o que eu entendi. Deixa eu ver. Você tá falando, por exemplo, quando chegar essa tesca aqui paraa aprovação do gestor, que é para análise de impacto do negócio, a gente já ter essa etapa aqui preenchida, que seria o o, né, o link do do request já gerado dentro do GitHub.  
**Rodrigo Silva De Carvalho:** É isso aí.  
**Julia Campos Torres Lage:** Bel, entendi.  
**Rodrigo Silva De Carvalho:** Que aí na na mudança aqui você deu um exemplo de um para um,  
**Julia Campos Torres Lage:** Tá.  
**Rodrigo Silva De Carvalho:** né? Eu tô fazendo um PR de uma de uma tesque que tá indo para PRD,  
**Julia Campos Torres Lage:** É test.  
**Rodrigo Silva De Carvalho:** mas eventualmente eu posso ter um PR com três tesques dentro porque são bem pequenas que vão  
**Julia Campos Torres Lage:** Entendi.  
**Rodrigo Silva De Carvalho:** compor uma mudança em  
**Julia Campos Torres Lage:** Entendi. Tá. Tá.  
   
 

### 00:08:27

   
**Rodrigo Silva De Carvalho:** produção.  
**Julia Campos Torres Lage:** Eh, hoje isso não acontece. Eh, para eu pensar, tô pensando assim, como implementar isso. Ô, ô, Ariel, você sabe se a gente consegue ter, por exemplo, a gente mexer dentro do projeto ali onde o pessoal abre essa tesca de de currquest, né, pensando no board de engenharia, tá? Eh, a gente colocar um eh, como é que chama? um formulário solicitando um campo obrigatório. Então, por exemplo, ter esse ter um formulário e ter ali link do GitHub,  
**Ariel Kauan:** Você  
**Julia Campos Torres Lage:** sei lá, e aí exigir que a pessoa preencha isso.  
**Ariel Kauan:** diz o hoje o o vamos lá olhando pro pro atual, né? Hoje tem esse ticket que é uma das últimas das tuas etapas ali do do arquivo que gera automático, né? Você diz daquir que ter outro  
**Julia Campos Torres Lage:** Isso não, eu digo do início, por exemplo, porque assim, como que como que nasce uma necessidade de uma mudança, né? Alguém vai lá e identifica, isso falando do cenário de hoje, alguém identifica a área, entra em contato com a engenharia,  
**Ariel Kauan:** Sim,  
**Julia Campos Torres Lage:** o o dev vai lá e fala assim: "Ah, isso vai se tornar uma mudança, então vou abrir uma tesca aqui para  
   
 

### 00:09:40

   
**Ariel Kauan:** sim. Então,  
**Julia Campos Torres Lage:** mim".  
**Ariel Kauan:** sim, sim e não, porque hoje os times inteiro que estão usando o Kit Hub, que fazem todo esse processo, não necessariamente tem um tipo de item que se chama ali de mudança, né? Então, basicamente, é qualquer tipo de ticket que o time vende, vai designar ali lá no final uma PR, por exemplo.  
**Julia Campos Torres Lage:** อ  
**Ariel Kauan:** Eh, eu sei que não tem nada a ver com o fluxo aqui, né? Mas eu precisei fazer um ajuste na Siior, que gerou um problema aí esses dias. E aí eu precisei fazer um um pull. Eu botei o meu ticket de gira, porque foionde as pessoas recortaram o problema, né? Então cada um vai ter um estilo de ticket e aí a gente fazer um campo obrigatório teria que  
**Julia Campos Torres Lage:** Pera aí que  
**Ariel Kauan:** ser teria que ser padrão para todos os tipos de tela de todos os esquemas.  
**Julia Campos Torres Lage:** padrinar.  
**Ariel Kauan:** Então complicaria demais,  
**Julia Campos Torres Lage:** É, é. Por que que eu tô perguntando,  
**Ariel Kauan:** né?  
**Julia Campos Torres Lage:** tá, Rodrigo? É possível assim, eh, implementar isso no fluxo, não é um problema. Só que nesse contexto de não ter como padronizar um formulário, porque a gente tá falando de qualquer formulário, eu não consigo obrigar que a pessoa, né, colocar um campo ali que vai chamar essa atenção para quem tiver preenchendo.  
   
 

### 00:10:50

   
**Rodrigo Silva De Carvalho:** É que eu tinha eu tinha entendido, talvez eu tenha entendido errado, tá?  
**Julia Campos Torres Lage:** Да.  
**Rodrigo Silva De Carvalho:** Eu tinha entendido que a gente ia abrir um novo formulário no Gira do tipo Requisição de mudança. E aí esse formulário é que a gente ia trabalhar nesse novo pipeline. Então o vou vou falar assim como é que o dev faria, né?  
**Julia Campos Torres Lage:** Ah.  
**Rodrigo Silva De Carvalho:** Na minha cabeça pelo menos eu vou abrir uma requisição de mudança e aí claro, uma primeira versão minimalista, depois a gente evolui, mas numa primeira versão deve entra ali e abre uma requisição de mudança. Dentro dessa requisição, ele vai ter um formulário a ser preenchido, minimalista. coloca ali a descrição do que tá indo para PRD, embaixo ele colocaria ali o link do PR.  
**Julia Campos Torres Lage:** Entendi.  
**Rodrigo Silva De Carvalho:** Aí esse esse formulário iria para mim como aprovador de o manager de engenharia. E aí após a minha aprovação, esse esse ticket estaria habilitado para que o sênor o o ou inverso, tá? A gente pode discutir aqui ou primeiro o a parte técnica aprova e só fica pendente a minha aprovação na mudança.  
**Julia Campos Torres Lage:** a  
**Rodrigo Silva De Carvalho:** Eu acho que esse seria até o caminho mais fácil, mas é que eu acho que vai gerar um pouco de complexidade.  
   
 

### 00:11:57

   
**Rodrigo Silva De Carvalho:** Se no GitHub a gente conseguir segurar a ida para PR só depois da minha aprovação, seria o caminho ideal. Mas senão a gente pode trabalhar aqui como qual o melhor caminho,  
**Ariel Kauan:** Perfecto.  
**Rodrigo Silva De Carvalho:** mas um teria que segurar o outro, entendeu?  
**Ariel Kauan:** É a aí a a a ideiação  
**Rodrigo Silva De Carvalho:** para que não adiantaria aprovar numa perspectiva de impacto de negócio, mas aí quando o PR fosse avaliado pelo Seno, ele ia falar: "Não, esse per tá quebrado, não vai  
**Ariel Kauan:** Não.  
**Julia Campos Torres Lage:** Não, eu entendi. É, é o que é você entendeu?  
**Rodrigo Silva De Carvalho:** subir".  
**Julia Campos Torres Lage:** Eh, diferente do que eu expliquei, mas eu acho que tem que ser da forma que você entendeu. É porque assim, nesse momento eu não tava considerando um formulário de mudança que que o deve fosse preencher, mas para fazer funcionar o fluxo vai ter que ser. É que hoje não é assim,  
**Rodrigo Silva De Carvalho:** Mhm.  
**Julia Campos Torres Lage:** né? Hoje é a tarefa puramente ali do board que vira uma uma por request,  
**Rodrigo Silva De Carvalho:** Sim,  
**Julia Campos Torres Lage:** só que a gente vai ter que ter uma etapa mais. Então assim, eu vou ter a minha tarefa como deve lá no meu board, mas eu vou ter que criar um formulário de mudança.  
   
 

### 00:12:51

   
**Rodrigo Silva De Carvalho:** isso.  
**Julia Campos Torres Lage:** É, não. OK. Tá faltando uma etapa aqui no meio, no  
**Ariel Kauan:** É, esse aí no caso já quase se mistura com o que a gente tava comentando bem no princípio da nossa conversa,  
**Julia Campos Torres Lage:** caso.  
**Ariel Kauan:** né, que teriam dois tipos de mudança, a mudança de engenharia e a mudança de qualquer outra área de de tecnologia,  
**Rodrigo Silva De Carvalho:** Exato.  
**Ariel Kauan:** né, né?  
**Julia Campos Torres Lage:** Isso é é se esbarra na mesma questão que a gente tava discutindo com as dois like aquela  
**Ariel Kauan:** Porque isso é é o o grande problema é  
**Julia Campos Torres Lage:** vez.  
**Ariel Kauan:** esse até foi o que eu antes até de você chamar, Rodrigo, esse papo, eu tava falando com a Júlia já e falando: "Nossa, o nosso processo de gestão de mudanças e de gestão de problemas, a gente não tem aqui, né, uma gestão de problemas". Falei, a gente precisava ter e que fosse um projeto específico, separado assim, né? Então o o cara da engenharia pode ter lá tesque dele que ele tá atendendo, bug, alguma coisa assim. Mas deveria ter um projeto específico que a pessoa vai ter que criar um formulário copiando e colando campinho para ficar um padrão perfeito.  
   
 

### 00:13:46

   
**Rodrigo Silva De Carvalho:** É, não precisa nem ter tanta coisa nesse formulário, numa primeira versão. Pode ter só um descritivo ali,  
**Ariel Kauan:** Não.  
**Rodrigo Silva De Carvalho:** quem são os aprovadores e o link do artefato que tá indo para PRD, entendeu? Depois a gente poderia  
**Julia Campos Torres Lage:** É,  
**Ariel Kauan:** É isso.  
**Julia Campos Torres Lage:** deixei  
**Ariel Kauan:** É, essa tinha sido a minha sugestão na época.  
**Rodrigo Silva De Carvalho:** evoluir.  
**Ariel Kauan:** E, pô,  
**Julia Campos Torres Lage:** S.  
**Ariel Kauan:** deixa eu pensar, porque o que a gente pode esbarrar aí é os times eh falarem desse impacto que vai ter em criar essa demanda, né? Eh,  
**Julia Campos Torres Lage:** É,  
**Ariel Kauan:** mais tempo de demora.  
**Julia Campos Torres Lage:** eu ia. É,  
**Ariel Kauan:** Aí o que a gente poderia talvez fazer seria  
**Rodrigo Silva De Carvalho:** Isso assim, vamos combinar que é extremamente justificável,  
**Julia Campos Torres Lage:** é,  
**Rodrigo Silva De Carvalho:** né? Nada.  
**Ariel Kauan:** é com certeza,  
**Julia Campos Torres Lage:** é.  
**Ariel Kauan:** com certeza o que a gente pode fazer bem, como você comentou, um formulário mega simples para facilitar, né, ou eh algum fluxo de automação também, mas aí eu teria que ver a amarração disso por trás, se eu consigo deixar, tipo, criar uma automação que cria o tint paraa pessoa, só que sem faltar nenhum campo, né?  
   
 

### 00:14:48

   
**Ariel Kauan:** Não preciso  
**Rodrigo Silva De Carvalho:** eh lá na frente, e aí a gente pode usar e abusar de modelos aqui,  
**Ariel Kauan:** validade.  
**Rodrigo Silva De Carvalho:** mas lá na frente o PR do dev estaria tão completo com o artefato que tá indo pra produção que o comentário do PR já poderia ser a descrição do ticket da mudança e já classificar qual é o tipo de mudança, se é normal, se é urgente, se é sabe, planejada,  
**Ariel Kauan:** Isso é,  
**Rodrigo Silva De Carvalho:** não planejada.  
**Ariel Kauan:** eu até tinha sugerido,  
**Julia Campos Torres Lage:** Eh,  
**Ariel Kauan:** né, no no num dos primeiros papos ali, que as descrições do PR poderiam ir pro ticket,  
**Rodrigo Silva De Carvalho:** Então,  
**Ariel Kauan:** né, já que hoje uma das últimas etapas ali é fazer a criação desse ticket do Gira. Falei, pô, se já tem o PR, pega as informações todas do PR, cola no ticket e deixa ali imutável, né?  
**Rodrigo Silva De Carvalho:** não  
**Julia Campos Torres Lage:** É assim, eu eu acho que, né, claro que podemos ter resistências aí ao longo do caminho por ser uma nova etapa, né? Vamos colocar assim um preenchimento nesse pelo menos nesse primeiro momento manual, mas a gente facilita o que conseguir assim, reduz quantidade de campos, coloca uma coisa mais simples. Eu vou atualizar porque realmente ficou faltando esse  
   
 

### 00:15:55

   
**Rodrigo Silva De Carvalho:** E e vou e eu vou te dizer, pra gente gerar a necessidade,  
**Julia Campos Torres Lage:** pedaço.  
**Rodrigo Silva De Carvalho:** como eles são extremamente criativos, eles vão dar um jeito de automatizar.  
**Julia Campos Torres Lage:** É,  
**Rodrigo Silva De Carvalho:** É,  
**Julia Campos Torres Lage:** também eu pensei nisso também.  
**Rodrigo Silva De Carvalho:** é simples  
**Julia Campos Torres Lage:** É, eh,  
**Rodrigo Silva De Carvalho:** assim.  
**Julia Campos Torres Lage:** vou acrescentar esse campo porque aí só ficou faltando essa etapa, então, porque de fato ela é a etapa final. Aí, Ariel, tenho uma dúvida. Se esse fluxo fechar dessa forma, em que essa etapa da do preenchimento do formulário do Gbood do Gira seja feito antes de acontecer todo o processo da mudança, a gente precisa remover essa etapa final onde é criado ali o tesc a tesca automática, né, que funciona hoje com o changement, porque a gente tá transferindo essa última etapa pro início do fluxo. Você entendeu?  
**Ariel Kauan:** Sim, pode pode remover.  
**Julia Campos Torres Lage:** Ah,  
**Ariel Kauan:** Daí é só uma integração que foi desenvolvida por outro time,  
**Julia Campos Torres Lage:** não.  
**Ariel Kauan:** não foi nem por, por nós. Eh, e é só desabilitar ali ela ou se quiser manter para modo de histórico,  
**Julia Campos Torres Lage:** É que eu é eu tô pensando  
   
 

### 00:16:55

   
**Ariel Kauan:** pode manter também que não vai conflitar.  
**Julia Campos Torres Lage:** mais porque assim, pelo menos o histórico que eu tenho, desde que eu entrei e procurei saber sobre hoje os as tes que gera automático, na verdade foi criado pra gente ter um mapeamento do que foi feito. E aí, tipo assim, quando fecha o PR dentro do GitHub, ele gera o link do giras. Só que hoje, na verdade, ele não traz as informações que a gente precisaria para ter um mapeamento que foi feito.  
**Ariel Kauan:** Não,  
**Julia Campos Torres Lage:** E aí meio que tá uma coisa,  
**Ariel Kauan:** ele não faz nada.  
**Julia Campos Torres Lage:** é, tá um limbo de, sei lá, a última vez que eu olhei tava uns 30.000 tickets  
**Ariel Kauan:** É, é, é, é ticket sem informação,  
**Julia Campos Torres Lage:** geradas,  
**Ariel Kauan:** sem ação nenhuma. Só cria assim com com meia dú de palavra e pronto.  
**Julia Campos Torres Lage:** só cria e não faz nada. Só é. E aí, tá beleza? Então, beleza. Eh, eh, assim, entendo que o fluxos é esse. Vou só acercentar essa etapa que realmente não ficou claro ali. Então, qual que qual vai ter a mudança de forma geral, né?  
   
 

### 00:17:48

   
**Julia Campos Torres Lage:** Só repassando, a gente continua tendo ali a área. Solicitante entende a demanda, entra em contato com a engenharia, analisa o que que vai ser o projeto, a necessidade. Eh, o que altera? A engenharia, veja de abrir a mudança com base na tesca do board de tarefa mesmo, vai ter um formulário do gíja específico para mudança. E aí nisso ele já vai ser criado por request dentro do GitHub, pelo menos a primeira versão, né? Ali eh preenche esse formulário do Gira para reportar, né? essa essa mudança e aí chega pra aprovação do gestor, no seu caso, Rodrigo, vai chegar para você preencher o link do GitHub e aí você vai validar qual que é o impacto do negócio, qual que é o impacto das áreas, quem qual que é o esforço e assim, né, se tá preenchido corretamente. Se não tá, você vai conseguir buscar com a pessoa também. Se não tiver, você vai ver o nome lá. E aí segue o fluxo normal, né, que preenche as informações, vai paraa sua aprovação, você aprovando aí já vai tá em aprovação, né? Se ele vai criar, tá? a a o o request antes de preencher o formulário para você, a sua a aprovação do GitHub já vai tá rodando, tá?  
   
 

### 00:18:56

   
**Rodrigo Silva De Carvalho:** Aí demora  
**Julia Campos Torres Lage:** Se ela for automática, se ela for manual, não necessariamente, tá? E aí assim, a gente define o processo de quais eh equipes, né, de fato devem ser enviados para aprovação em caso de mudanças SCD, que aí tá nesse nesse termo de ser,  
**Rodrigo Silva De Carvalho:** É nesse primeiro escopo.  
**Julia Campos Torres Lage:** né? É. E aí enviando para aprovação lá é paralelo assim, lá vai tá em aprovação, aqui você vai estar em aprovação para seguir e fazer o M. Ele vai depender das duas aprovações de qualquer forma, tá?  
**Rodrigo Silva De Carvalho:** deveria, mas a gente vai conseguir fazer isso.  
**Julia Campos Torres Lage:** E então eu tô pensando nisso aqui agora porque a partir do momento que a pessoa aprovar dentro do GitHub, o Dev já consegue fazer o merge e aí eu não vou ter como saber. Tipo assim, às vezes a tesque vai est em aprovação por você, mas o cara, mas eu abri e já mandei pro Ariel. O Ariel já provou dentro do GitHub. Nada me impede de eu ir lá e fazer um  
**Rodrigo Silva De Carvalho:** e a aprovação desse PR, eh,  
**Julia Campos Torres Lage:** mecho.  
**Rodrigo Silva De Carvalho:** Eh, é, tem tantas formas de fazer, mas todas elas geram um pouco mais de complexidade.  
   
 

### 00:20:17

   
**Julia Campos Torres Lage:** Eu não, eu não sei uma forma de travar. Não sei, Arel se você sabe uma forma de travar assim no momento em que eu deve criei o formulário de eh, tendo gira e coloquei o link do PR que eu abri já tem como eu travar para esse PR só serergeado, executado depois da aprovação do gira, da tesca do gira.  
**Ariel Kauan:** Ótima pergunta. Não sei te dizer, hoje ele é feito por time, né? Então, ã, naquele repositório vai ter um, ele pertence a um time, naquele time tem as pessoas do time e aí das pessoas do time sempre fica alguém ali como aprovador. Então, é feito um gerenciamento mais ou menos assim, é o que eu conheço, né? Não sou muito bom nessa parte do GitHub,  
**Julia Campos Torres Lage:** Aham.  
**Ariel Kauan:** então teria que mudar a estratégia no GitHub, né? E aí eu já  
**Julia Campos Torres Lage:** É,  
**Ariel Kauan:** conhecimento.  
**Julia Campos Torres Lage:** é. Eu eu pensei foi  
**Rodrigo Silva De Carvalho:** Talvez o time de foundation ali saberia ajudar.  
**Julia Campos Torres Lage:** nisso,  
**Rodrigo Silva De Carvalho:** Não saberia.  
**Ariel Kauan:** Isso teria que ser com a eu,  
**Julia Campos Torres Lage:** é,  
**Rodrigo Silva De Carvalho:** Não é porque senão não vai senão vai  
   
 

### 00:21:17

   
**Julia Campos Torres Lage:** saberia.  
**Ariel Kauan:** a Marina. M.  
**Julia Campos Torres Lage:** É sim.  
**Rodrigo Silva De Carvalho:** ficar para inglês ver,  
**Julia Campos Torres Lage:** É porque o único jeito disso não acontecer seria a pessoa não ter que necessariamente te informar o  
**Rodrigo Silva De Carvalho:** né?  
**Julia Campos Torres Lage:** link do request que a gente colocaria travado assim, a menos que a tese, o processo seria eu recebo a demanda, eu abro a tesque eh de mudança pro pro meu gestor lá no Gira e somente depois de aprovado eu abro o git a PR no GitHub.  
**Rodrigo Silva De Carvalho:** Mas nada impede dela,  
**Julia Campos Torres Lage:** OK.  
**Ariel Kauan:** Ja.  
**Julia Campos Torres Lage:** Aí a gente vai travar o eh seguir.  
**Ariel Kauan:** He.  
**Rodrigo Silva De Carvalho:** nada impede dela fazer o pé e seguir, entendeu?  
**Julia Campos Torres Lage:** É, tá. A gente Mas assim, a gente pode não puxar um papo. Acho que não, acho que até tem o pessoal de fond deixo aqui,  
**Rodrigo Silva De Carvalho:** Eu  
**Julia Campos Torres Lage:** mas consigo participar exatamente dessa agenda. É um pouco complicado, mas é, eu posso colocar como próximo espaço da gente puxar  
**Rodrigo Silva De Carvalho:** acho que essa é a única perninha que vai tá faltando ali.  
**Julia Campos Torres Lage:** lá.  
**Ariel Kauan:** Deixa eu dar uma confirmada.  
   
 

### 00:22:18

   
**Ariel Kauan:** Eu acho aqui, eu tô pensando, eu acho que tem uma configuração de fluxo que eu consigo fazer por automação para ele fazer um uma aprovação automática em em pouco. Se eu puder fazer isso por dentro do gira, aí ficaria amarrado. Então, por exemplo, se o se se o time ali de eh da Marina ali da Inne fizerem o bloqueio dizendo que não vai ter o aprovador dos times e sim ficar dependente do Gira, aí no momento que o Rodrigo aprova no Gira já prova automático no GitHub,  
**Julia Campos Torres Lage:** อ  
**Ariel Kauan:** né?  
**Rodrigo Silva De Carvalho:** É, ou fica dois aprovadores, por exemplo,  
**Julia Campos Torres Lage:** Mas  
**Rodrigo Silva De Carvalho:** eu aprovo e aí o o líder técnico aprova pelo gira o PR e aí  
**Ariel Kauan:** Sim.  
**Rodrigo Silva De Carvalho:** ele vai  
**Julia Campos Torres Lage:** é,  
**Rodrigo Silva De Carvalho:** direto.  
**Julia Campos Torres Lage:** seria os as duas aprovações no gira, mas essa segunda aprovação seria a pessoa já ter olhado lá dentro do GitHub.  
**Rodrigo Silva De Carvalho:** Isso aí.  
**Julia Campos Torres Lage:** É, é uma  
**Ariel Kauan:** Dá para ser que aí dá para ser ou ou no ou ou fazendo tudo pelo próprio gira,  
**Julia Campos Torres Lage:** possibilidade.  
**Ariel Kauan:** né? Então, duas etapas de aprovação no gira, né?  
**Julia Campos Torres Lage:** É, a gente é é porque falta só esse step assim, considerando o fluxo todo.  
   
 

### 00:23:28

   
**Julia Campos Torres Lage:** Esse esse é o único gap que a gente precisa conseguir resolver para ter o fluxo fechado e aí a gente pensar assim, né, comunicar, criar o formulário de de versão assim de teste para ver o fluxo rodando e tal. Uhum. Tá? E aí eu eu puxo de toda forma, eu vou eh nos próximos 15 dias eu vou tentar uma agenda aqui, incluir alguém de foundation. Eh, vou te colocar, Rodrigo, assim, se conseguindo participar, ótimo, mas eu imagino que sua agenda seja um pouco mais complexa do que todo mundo. E aí eu te coloco como opcional, mas coloco o Ariel também. E a gente tenta achar uma solução junto com eles sobre isso. E aí a gente fecha esse fluxo.  
**Rodrigo Silva De Carvalho:** para ver  
**Julia Campos Torres Lage:** E eu já comecei a trabalhar aqui nos próximos passos pensando no nas fases que você reportou lá naquele documento do Banco Central. eh, fazer um, faz dois, faz três,  
**Rodrigo Silva De Carvalho:** Uhum.  
**Julia Campos Torres Lage:** mas para assim que a gente tem que ver a parte ali de AM que a gente também se comprometeu a ter uma gestão de acesso dentro do dos repositórios. Então, não sei como que ficou isso com a implementação ou não do IDM, né, porque lá eu vi que a gente mencionou o AD, mas eu não sei se seria necessariamente agora com AD e alguns outros contos que eu vi que tá lá, eh, pra gente pensar nas atividades mesmo assim igual a gente falou, né, de comunicar num aula handc que esse fluxo vai acontecer, qual que é a necessidade, passar pela  
   
 

### 00:24:52

   
**Rodrigo Silva De Carvalho:** Inclusive o inclusive o Marguros me procurou hoje porque a gente precisa começar a reportar as revoluções que a gente se comprometeu. Então, a gente tem o deadline de junho, que é o que a gente já combinou,  
**Julia Campos Torres Lage:** Hum.  
**Rodrigo Silva De Carvalho:** mas o Bassin quer acompanhar as evoluções até junho. A gente vai ter que começar a reportar o que a gente tá evoluindo  
**Julia Campos Torres Lage:** Tá, tá. Eu vou tentar assim paraa semana que vem,  
**Rodrigo Silva De Carvalho:** aqui.  
**Julia Campos Torres Lage:** considerando que tem um feriado de segunda e terça, né? Vou tentar paraa quarta que vem já um papo com o pessoal de fundo, desde quarta e quinta ali para explicar o fluxo, explicar como é que a gente chegou nisso aqui, enfim, todo o contexto dessas reuniões aqui. E a gente vê,  
**Rodrigo Silva De Carvalho:** Uhum.  
**Julia Campos Torres Lage:** eu e vemos ali com eles como eh tratar essa primeira etapa ali de da aprovação,  
**Rodrigo Silva De Carvalho:** Tá aí,  
**Julia Campos Torres Lage:** que é o gap que a  
**Rodrigo Silva De Carvalho:** combinado. Só para aproveitar a oportunidade. Então, a minha sugestão aqui de segurar no PR, seja no Gira ou criar alguma forma diferente, é porque eu tô tentando chegar numa solução, mas a problemática que eu quero resolver é mediante as aprovações, eu coloco um artefato novo em PRD.  
   
 

### 00:25:56

   
**Rodrigo Silva De Carvalho:** Se Fundation trouxer uma solução diferente, melhor ainda, whatever.  
**Julia Campos Torres Lage:** Aham.  
**Rodrigo Silva De Carvalho:** Tá? Mas essa é a problemática a ser resolvida.  
**Julia Campos Torres Lage:** Maravilha.  
**Rodrigo Silva De Carvalho:** E um ponto importante é a gente não esquecer que dentro do fluxo de mudança existe o fluxo de rollback. Então o fluxo de hallback tem que tá previsto também.  
**Julia Campos Torres Lage:** É.  
**Rodrigo Silva De Carvalho:** Então ir lá marcar aquela mudança como habeck. Enfim, a gente precisa evidenciar que foi feito aí, quando foi que reverteu, em que momento produção teve mudança de estado,  
**Julia Campos Torres Lage:** Tá,  
**Rodrigo Silva De Carvalho:** né? o statement ali, então tem que tá previsto,  
**Julia Campos Torres Lage:** tá. Eu vou até acrescentar nesse fluxo aqui também a parte do HBAC,  
**Rodrigo Silva De Carvalho:** tá?  
**Julia Campos Torres Lage:** porque fica visual, pelo menos para as pessoas verem que a gente lembrou, lembrou disso.  
**Rodrigo Silva De Carvalho:** Exato.  
**Julia Campos Torres Lage:** É um bom ponto que o óbvio nem sempre é óbra e a gente acaba esquecendo de olhar, tá? E e aí,  
**Rodrigo Silva De Carvalho:** Exatamente.  
**Julia Campos Torres Lage:** enfim, conseguindo esse papo com Foundation, eh, eu já vou analisar as próximas atividades para todas aquelas fases que a gente olhou.  
   
 

### 00:26:57

   
**Julia Campos Torres Lage:** talvez tem alguma coisa que já está em andamento ou não.  
**Rodrigo Silva De Carvalho:** Mhm.  
**Julia Campos Torres Lage:** Eu comecei a anotar aqui eh com base no que eu tava lendo da documentação mesmo, eh, as frentes, né, que você que a gente se comprometeu naquele documento. Então, eu pretendo colocar aqui as microatividades do que precisa ser feito pra gente saber o que que já tem e eventualmente pode reportar pro Banco Central ou não.  
**Rodrigo Silva De Carvalho:** Tá  
**Julia Campos Torres Lage:** Então assim,  
**Rodrigo Silva De Carvalho:** bom.  
**Julia Campos Torres Lage:** expectativas daqui 15 dias é a gente ter algum alinhamento com foundation eh sobre esse gap e a gente teve pelo menos mapeado as primeiras atividades ali das frentes, um, dois e três para andar o fluxo, tá? Eh, acho que nosso prazo tá ficando um pouco apertado, né? assim, eu falo, a gente vai entrar em maio já, eh, e talvez a gente tem um papo mais semanal do que quinzen, não,  
**Rodrigo Silva De Carvalho:** É,  
**Julia Campos Torres Lage:** mas não nesse momento.  
**Rodrigo Silva De Carvalho:** eu acho bem prudente semana que até até a próxima Bwic a gente ter o fluxo fechado.  
**Julia Campos Torres Lage:** Eu acho que é isso, isso, exato. E aí a gente acompanha semanal e vê o que que já tem para reportar.  
**Rodrigo Silva De Carvalho:** Tá bom. E aí, pode me incluir e Júlia e Gariel? Podem me incluir, não tem problema. Eu dou um jeito de priorizar aqui e aí eu vou contribuindo ali junto com vocês, com o time de Foundation. Enfim, isso aqui é, por mais que vocês estejam atuando, é de interesse de todo mundo, então vira prioridade para todo mundo,  
**Julia Campos Torres Lage:** Sim,  
**Rodrigo Silva De Carvalho:** tá?  
**Julia Campos Torres Lage:** sim. Beleza, combinado.  
**Rodrigo Silva De Carvalho:** Fechou.  
**Julia Campos Torres Lage:** É isso.  
**Rodrigo Silva De Carvalho:** Belê,  
**Julia Campos Torres Lage:** Então, muito obrigada, viu, pessoal?  
**Rodrigo Silva De Carvalho:** obrigado. Até mais. Tchau. Tchau.  
**Ariel Kauan:** pessoal.  
**Rodrigo Silva De Carvalho:** Falou.  
   
 

### A transcrição foi encerrada após 00:28:26

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
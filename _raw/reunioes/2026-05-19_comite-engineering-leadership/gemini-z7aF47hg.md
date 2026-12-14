# ð Observações  

 mai. 19, 2026

## Comitê Engineering Leadership

convidado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com) [Sone \[Fabio Sonehara\]](mailto:fabio.sonehara@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Evandro Chimatti de Camargo](mailto:evandro.camargo@creditas.com) [~~Renato Zannon~~](mailto:renato.zannon@creditas.com.br)

Anexos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjA1MTlUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?usp=drive_web&tab=t.r9yt7agcq6m0) 

  
  

### Resumo

Revisão da nova pipeline de desenvolvimento com implementação mandatória de agentes autônomos em toda a engenharia.  
  
**Estrutura da nova pipeline**  
Implementação do plugin exige comando único nos repositórios para gerar arquivos canônicos e agentes de suporte. Fluxo diário simplificado automatiza etapas de desenvolvimento através de comandos específicos no Jira.  
  
**Transição para agentes autônomos**  
Empresa adota modelo de orquestração de agentes autônomos como padrão cultural obrigatório. Equipes devem adaptar a supervisão técnica conforme suas pilhas tecnológicas.  
  
**Rollout e métricas operacionais**  
Definida consolidação do analisador de Pull Requests como fonte de verdade para monitorar adoção. Embaixadores apoiarão a transição dos 50 squads para o novo ciclo.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Squads\] Executar comando inicial: Rodar o comando EAI e contest em cada repositorio do projeto apenas uma vez.
  - \[Thiago Goncalves\] Refatorar comandos: Simplificar a estrutura de comandos do pipeline reduzindo a quantidade para apenas 3 visando maior escalabilidade.
  - \[Thiago Goncalves\] Realizar inventario: Mapear os 50 squads para identificar aqueles com maior probabilidade de enfrentar dificuldades durante a transicao do modelo de trabalho.
  - \[A equipe\] Nomear embaixadores: Identificar uma pessoa em cada squad para atuar como embaixador ou dinamizador e oferecer suporte no processo de mudanca.
  - \[Thiago Goncalves, Aurélio\] Definir metricas: Estabelecer as metricas e as fontes de dados para o acompanhamento da produtividade e da adocao do novo modelo.
  - \[Aurélio\] Liberar acessos: Liberar o acesso de 15 a 20 analiticos ao MCP do Redshift para facilitar a experimentacao.

  
  

### Detalhes

  - **Visão Geral da Pipeline de Desenvolvimento**: Thiago Goncalves apresentou a estrutura da pipeline de desenvolvimento, que consiste em um plugin instalado na máquina do desenvolvedor. Foi estabelecido que cada squad deve executar o comando de "EAI and context" em cada repositório de projeto uma única vez. Esse processo aciona um agente responsável por gerar dez arquivos canônicos, incluindo dois arquivos de contexto de Markdown, arquivos de Edits e Cloud, além de oito agentes específicos para uso contínuo durante o desenvolvimento ([00:00:00](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.uqk3pxjykb6j)).
  - **Fluxo de Trabalho Diário**: Thiago Goncalves detalhou as macroetapas para o dia a dia, organizadas no Jira em fases de descoberta, refinamento, construção, portão de qualidade e entrega. Para manter a escalabilidade, foram definidos comandos simplificados, como o "/discovery" para gerenciar picos e funcionalidades grandes, e o "/refinement" para gerar refinamentos técnicos a partir de tickets do Jira. O fluxo exige validação humana em pontos cruciais antes da execução do comando "/test", que automatiza a construção através de agentes de desenvolvedor, bug, refatoração e interface de usuário ([00:01:21](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.os0vfswnf3wo)).
  - **Estratégia de Expansão do Modelo de Trabalho**: Foi discutida a estratégia de expansão do "Starter Kit", um conjunto de configurações e orientações, para toda a engenharia. Embora Thiago Goncalves tenha sugerido inicialmente um modelo de adoção sugestivo, a liderança debateu e concluiu que, embora as ferramentas específicas possam ser flexíveis, o modelo de trabalho — que prioriza a orquestração de agentes em vez da escrita manual de código — deve ser o padrão adotado pela empresa, visando a mudança de cultura produtiva ([00:04:55](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.gupf8zqdo09x)).
  - **Mudança de Filosofia de Desenvolvimento**: O grupo alinhou que o objetivo é transitar do conceito de "copiloto" (onde o humano escreve código com auxílio de IA) para um modelo de "agentes autônomos" (onde o humano atua como supervisor e orquestrador). Essa mudança de mentalidade é considerada estratégica, embora a implementação prática possa variar conforme a tecnologia de cada squad, como em sistemas legados ou pilhas de C\#, permitindo que cada equipe adapte o modelo de orquestração à sua realidade técnica ([00:12:02](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.wib7d8hez6j4)).
  - **Plano de Rollout e Suporte às Squads**: Para garantir a preparação para o terceiro trimestre, Thiago Goncalves propôs identificar um embaixador ou especialista em cada um dos 50 squads. Essas pessoas atuarão como dinamizadores para apoiar os times durante as próximas semanas de junho. O objetivo é assegurar que todos os squads estejam prontos para operar sob o novo modelo de orquestração de agentes no início do próximo ciclo ([00:16:42](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.62gbzxo55dgj)).
  - **Logística Operacional e Métricas**: Thiago Goncalves apontou que, como o plugin reside na máquina do desenvolvedor, as atualizações precisam ser gerenciadas de forma eficiente, possivelmente via ferramentas de IT Ops. Sobre as métricas de acompanhamento, o grupo discutiu a necessidade de revisar as fontes de dados, visto que o Code Climate apresentou limitações. Foi decidido que a equipe deve consolidar as fontes de verdade, como o analisador de Pull Requests, para monitorar a adoção do modelo, mantendo o foco na qualidade e produtividade ([00:19:25](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.gnojczwc9py1)) ([00:22:43](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.b6krt4xuka4u)).
  - **Próximos Passos e Reuniões**: Ficou definido que a apresentação do novo modelo de trabalho ocorrerá na reunião geral ("All Hands") da próxima semana. Em paralelo, a equipe realizará um inventário das squads para identificar aquelas que podem apresentar maior complexidade na transição, garantindo suporte direcionado. Além disso, a equipe planeja dedicar tempo na próxima semana para discutir a arquitetura de escalabilidade de projetos de seguros e avaliar a liberação de acesso ao MCP do Redshift para times de analíticos ([00:20:41](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.qbb9674fmbr1)) ([00:25:21](https://docs.google.com/document/d/1WPLw_wa949fKdnmxSMJg_bGvUtUaNA3RDaCz7aF47hg/edit?ouid=108913238464406425154#heading=h.lo5tywv22kz)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=O7QlVNTBFB9I8dp6iDbVDxITOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 19 de mai. de 2026

## Comitê Engineering Leadership - Transcrição

### 00:00:00

   
**Thiago Goncalves:** Cado, eu não quer não tenho nenhum de revisão. N na Lúcia quer  
**Ana Lucia:** Não é só para avisar, gente, Ricardo,  
**Thiago Goncalves:** falar  
**Ana Lucia:** eu vou ter que ir numa reunião com hospital agora urgente que apareceu de emergência. Eu deixei anotando aqui, eu vou só fechar tudo, entrar lá e depois eu vejo a transcrição, tá bom?  
**Thiago Goncalves:** perfeit sóar boa. Aqui eu pretendo passar rapidinho só para deixar vocês tudo na mesma página de comoar na nossa pipeline, tá? Então, basicamente é um plugin que fica na máquina do desenvolvedor. Então, eh, primeira coisa que cada squad precisa fazer é rodar esse comando de EAI e contest em cada repositório do projeto, tá? É só uma vez. E aí vai eh acionar esse agente que vai gerar 10 arquivos canônicos. Basicamente dois arquivos de context MD, o Edits e o cloud. E aqui oito, oito agentes que é mais específicos, tá? Que é o que vai em toda vez que rodar para ele vai utilizar como passar rapidinho outro. Não, esse seria o primeiro passo para cada quem dois.  
   
 

### 00:01:21

   
**Thiago Goncalves:** Isso. E aí, eh, agora entrando especificamente no dia a dia ali, já pensando em nível gira, tá, gente? Então, eu quebrei aqui em macroetapas, tá? De descovery, refinamento, build, quality gate, entrega. E aí, como é que vai funciona, né? Basicamente a gente a gente tentou traduzir em poucos comandos para conseguir ser o mais escalável possível no dia a dia do dev. Então, teria um comando de barra discovery onde basicamente ele vai rodar em um contexto de spike. Então tem um spike, ele vai assim barra barra discover, coloca o link da spike, ele vai começar a questionar ele, enfim, ele vai gerar um plano, tá, de basicamente histórias. E a mesma coisa para features grandes também serve esse comando. E aí esses são os dois agentes que ele vai orquestrar. E aí a gente utiliza esse artefato aqui para interagir e dar o output, tá? Isso, esse, essa estrutura serve pros outros também, tá? Então, basicamente, quando já tem as histórias já bem quebradas, temos o refinamento de forma mais tec.  
   
 

### 00:02:19

   
**Thiago Goncalves:** Então, ele vai pegar esses esses tickets do gira, vai colocar o comando barraplin ele vai orquestrar todos esses outros agentes, tá? E aí na maioria das vezes vai utilizar o spec, então o próprio agente vai entender quais são os agentes que vai orquestrar. Então, se for uma tesque de front end, ele vai utilizar tesque de front end, enfim, tá? Então, basicamente aqui ele vai gerar o refinamento mais técnico de como deve fazer. E aí eu tô colocando esses espaços porque é justamente nesse espaço de comando é onde entra o de, onde ele vai fazer a validação. Então ele vai gerar o plano macro em macro vai validar, vai rodar o plano, vai rodar, vai entender como como vai ser feito. O dev entra novamente para entender se tá fazendo sentido. A gente tá fazendo dessa maneira justamente porque a gente entendeu que essa é a parte crucial do fluxo, que se não fizer isso bem direito, ele vai ter que fazer, refator refazer na parte do PR, na validação do PR. Então a gente precisa por enquanto, né, todas as tarefas nós estamos tendo esses dois pontos de validação e quando entender que tá tudo bem no planejamento, ele vai rodar um barra tesquec e aí roda tudo automático, tá automatizado.  
   
 

### 00:03:28

   
**Thiago Goncalves:** Então tem alguns agentes que a gente construiu de developer, bug, refactor, UI e aí conforme ele vai tratando, ele vai chamar o próximo agente de revisar e para abrir o PR, tá? Então, é dessa forma que a o squad CC tá trabalhando, tá com esses devidos eh MCPs. Beleza? Alguma dúvida por enquanto? Então, entre entre cada bloco desses a gente tem uma revisão humana hoje. Isso. Tá bom. en comando slide a field que validando cada não é automático quando o usuário tesqueentes O outro ponto de observação, ele pode, existem, a gente criou vários comandos, tá? Então, se ele quiser rodar individualmente, ele pode, ah, só quero revisar, vai ter um comando de revisar, mas na teoria ele só vai usar essas daqui, só para simplificar a forma de de tá onde ele roda o EVAL aqui. O teste é no review, review report, no artifão. Ah, o review report ali tá b que esse teste basicamente é um grande loop de tudo que a gente já tinha feito em pedacinhos. Quality qu? Ah, quality review.  
   
 

### 00:04:55

   
**Thiago Goncalves:** Não, review. Ah, tá. No olhas de amanhã vai ser na semana que vem o né? Ah, semana que a gente mudou. Sim, sim, sim. Certo. Olhaas, vocês vão apresentar isso mesmo ou qual é a ideia? Estamos pensando ainda. Eu acho que o que sair daqui de conclusão de plano a gente pensa o que a gente vai mostrar, tá? Então aqui já é falando um pouquinho do plano de expansão. A gente tá chamando tudo isso aqui de starer kit, que é a configuração, o que que tem que fazer, como funciona, tá? Então a ideia é é o que você comentou, tá, Fortn abertura geral para 100% da engenharia de uma vez só, tá? E aí a gente até colocou com o segundo pular aqui de ser sugestível e não impositivo. Sugestivo de ó, temos essa ferramenta, podem utilizar ao invés de ser um negócio realmente obrigatório, tá? E eh está mais que avançar. Isso aqui não fez muito sentido.  
   
 

### 00:05:49

   
**Thiago Goncalves:** Peço desculpas, ele gerou aqui, mas beleza. Pode voltar. Deixa eu eu eu tô pensando ali no lance do sugestivo, não, em positivo. Eu acho que deveria ser algo que é o nosso modelo. É, não, eu não, eu vou ser bem honesto, que eu não acho, eu acho que tem que ser o modelo que a gente vai buscar. Eu não acho que tem que ser uma sugestão. Eu entendo o ponto que que o que vocês estão colocando é pente recomendado. Não, mas eu acho que a gente não tem que ser, não tem que ser. A gente colocou em doce do Ricardo Sérgio pouco. Mas é que eu acho, eu acho que tem uma discussão, a gente tava falando hoje de manhã sobre isso, né? a gente a gente quer criar os nossos salvaguardas aqui para que isso, para que isso aconteça de uma maneira legal e que seja produtivo. Mas aí eu acho que o caminho não é o lance de ser uma sugestão. Eu acho que é muito mais a gente, acho que pegando o ponto do recapo, a gente entender qual é o quais são os times que vão precisar de mais ajuda.  
   
 

### 00:06:45

   
**Thiago Goncalves:** Exato. Que aí o Evandro e o Aurélio vão ter que ficar mais perto. E tem uns times que vão adotar isso muito rápido, mas que fique claro para todo mundo que esse é o nosso modelo. Acho que só mas eu acho que assim e o processo em si para mim ele é sugestível, tá? O processo no final do dia, eu não quero eh para mim tanto faz a pessoa tá rodando o processo de desconto de teste que se o código já tá gerando é 100% e ela não tá tendo escrever código e ela tá sendo produtiva no dia a dia dela para mim não. Mas o que que é sugestiva? Não entendi o que é sujetivo. Obgestivo. No final do final do dia eu quero que ela pare de escrever código na mão. E ela quere, eu quero que ela orquestre a que roda aquele papel. Se ela quer um papeline dela própria, sabe? E ela tá sendo produtiva, tá seguindo todo fo, tá pegando curso no final do dia. Eh, tudo bem. Não, mas uma coisa é o pipeline concreto que vocês tem que ver com a apertura.  
   
 

### 00:07:44

   
**Thiago Goncalves:** apertura ser que vamos a dar esse starter kit disponible para toda o mundo. Então eu eu posso entender que é sugestivo o uso do started kit, mas não é sugestivo a mudar a forma de trabalhar. Então é isso que então vamos trabalhar para mim é sugestiva. Isso é que são coisas diferentes, né? E acho que isso fala muito com com a minha preocupação inicial que a gente tá endereçando ali, que assim, nem todo time vai usar isso da mesma maneira, velho. Acho que todo time deveria experimentar isso. É que a gente até conversou, não necessariamente o que eles fizeram, estão fazendo, vai conseguir generalizar para todos os e aí deveria ser. Vamos para o mesmo eh isso até vai de frente com aquela, a mensagem que a gente tá passando para todos os tripulantes que a gente não quer proibir nada e não quer impedir a experimentação. Por isso a questão do sugestível ali, a gente montou tudo que ele precisa usar, mas se a pessoa tiver um jeito dela de fazer exatamente a mesma coisa, sem usar a nossa ferramenta e ela, como o A falou, tá entregando e a qualidade não tá pior do que a gente esperaria, mas se ele quiser usar R pilot, por exemplo, se a gente ainda tem um contrato e tem uns clientes mas se a gente decidir, a gente não quer, não, mas um segundo, um segundo, um segundo, segundo, temos duas coisas distintas, uma coisa é o conceito.  
   
 

### 00:09:05

   
**Thiago Goncalves:** da forma de traballar, o conceito da forma de facer todo o ciclo de desenvolvemento de son unha coisa e estratégica, elevada outra coisa mais aterrizada, máis de detalle é o uso do starter kit para fazer iso, non? Então no segundo eu concordo, entendo que o mesmo acontece agora mesmo cada vez todos os desenvolvedores traballan da mesma maneira agora mesmo a mesma idea. Pode ha diferentes formas de facer código e esa flexibilidade temos que ter, non? Então eu non sería impositivo en você ten que facer uso si ou si do starter kites 10 artefactos. Eso é uma ferramenta que vamos a disponibilizar a todos os squats para acelerar, facilitar o processo de começar a mudar a forma de trabalhar. Mas o conceito de mudar a forma de trabalhar, esse não é sugestivo. Eu tampouco falaria de impositivo. É ese modelo da forma de traballar. O modelo da Creitas de traballar para fazer show eh a partir de agora vai ser ese como forma de traballar. ferramentas concretas que cada escolar cada va usar para traballar forr una forma de facilitar a mudança, no? Mas desde ese punto de vista o que para debería ser o máis para provocar a mudanza da forma de traballar e que en que tr que tr quemos que todos os squats muden a forma de traballar que trcir que deul todos squads van a tener que  
   
 

### 00:10:38

   
**Thiago Goncalves:** traballar escriber de código orquestando varios en todo ciclo etcera etcera no un menso que de trasladar a todos os próxima semana No olhas tomar uma decisión que queremos aproveitar o novo ciclo de G3 para mudar a forma de traballar porque creemos que achamos que facer e vamos un pouco atrasados con respecto a outras compañías, non? para facilitar o processo de como transitar mudança, vamos a disponibilizar o starter kit, vamos a dar certo soporte, etc. Mas vocês têm acertar a liberdade, né? Se deixar a liberdade preocupação, não vamos concluir nome de produto como vai trabalhar que leve copo não é chat. É, sim. É, a gente pode usar o Cop não pode então a sua preocupação ali é que a gente vai ter a mesma forma de trabalhar o conceito do GitHubilot é que tipicamente as pessoas quando v usando GHubilot están escrevendo código. están escrevendo o código directamente, pessoalmente com o soporte, não é? É é o conceito do copilot, não? Que a IA faz de copilot para facilitar, aumentar as capacidades do humano fazendo tarefas e e esse não é a mudança da forma de trabalhar. A mudança da forma de trabalhar que queremos que o humano vá a orquestar os agentes fazendo as tarefas eles mesmos, não?  
   
 

### 00:12:02

   
**Thiago Goncalves:** Então por isso é eu posso usar o vai que a palavra copilot no nome é ruim. É, eu uso é no meu dia a dia ali igual é ruim. Não, mas é é é ruim para copilot. Eu não estou dizendo está prohibido fazer uso de git. que forma de traballar olviden de o conceito esentes o modelo de chat, o modelo de copilot e o modelo deente autónomo conceito geral no eneral a volte nos últimos anos foi primeiro GPT un interfaz conversa falar e pesquisar etc. Segundo passo foi não não eh pode ter um copail que vai estar ajudando a você nas tarefas que você está fazendo. A seguinte paso foi não não é um copailos ajudando a humano, é a viceversa. é humano ajudando a gente a fazer as tarefas autonome. Não, não, esse é o punto, evitar copilot, não deja copilot como ferramenta, mas copilot como forma de trabalhar. No final do dia eu quero que o o ano que pegue e eu a gente faça. Então no final é é alinhar o modelo de trabalho que a gente quer sei lá pegar um exemplo tem times que são essencialmente backend eles não vão ter o passo de design de valção da mesma maneira que que o tinha não vai ter exatamente do jeito que talvez eles tenham uma necessidade própria deles que precise ser feita em complemento ao que foi feito aqui em contraponto que você tá falando, a gente estava falando mais cedo de tem mais dois casos de uso que a gente gostaria de experimentar antes de jogar para todo  
   
 

### 00:13:47

   
**Thiago Goncalves:** mundo. A gente vai ter que fazer isso nessa próxima semana, que é com o time que tem a stack de C\#ARP lá da Seguros e alguém que tem uma alguma stack mais legada, mais complexa pra gente ver a qualidade da saída que a gente vai ter ainda. Si, mas eu concordo e se temos varios casos e podemos mostrar no olh perfecto mas ao mesmo tempo eu acho que cada squad vai ter que recorrer ese camino por si mesmo cada squad o mesmo camino que vocês recorreram nos últimos tr meses vamos a pedir a cada squad recorrer por eles mesmos não e deberíamos ter talento geral nos squads para poder facer iso não de novo, o gargalo vai ser se dentro squads de repente temos cinco esquis que temos dúvidas dentro de squad e tal, se não é o caso como vamos a dar certo suporte, apoio para facilitar essa mudança fala que o harness engineering não é uma opção que é o modelo, mas o harness pode variar por squad. É isso conceitualmente isso. Modo de trabalho, né? O harness é modelo de trabalho, mas o mas o harness ele varia, pode variar. Harles één un concepto do nivel a mudança la forma de traballar no impositiva ma traballar de créditas não vamos a imponer se não queres se pode ir de créditas não falemos de impositivo é o mesmo.  
   
 

### 00:15:14

   
**Thiago Goncalves:** la forma de traballar para mora for explicar que es simplista que perfecto, etcétero que a mudança é que vocês não van a escrever código diretamente uma linha como Aurélio, você não escreveu nenhum linha nos últimos se meses diá porque estar aí antes fazendo as diferentes tarefas do ciclo de eso é O conceito esa é a mudança, não passar de escribir código a orquestar aentes e supervisar e abraçar aentes, não? Esse conceito ese modelo que queremos ter e que queremos garantir que a comoo de que tramos a ter todos os qu listos para facer. Outra cosa é qual son as ferramentas, os artefactos, se a usar, etc. liberdade como sempre liberdade para poder fazer uso diferentes ferramentas e uma dúvida operacional na prática no final das contas para você construir essas coisas também você precisa e para experimentar você também precisa um pouco de tempo para conseguir fazer de aprendizado. Eu acho que deixar muito orgânico no time pode ser que isso não funcione. Exato. Eh, então minha dúvida é, será que aqui a gente deveria trazer os specs também como um responsável a pessoa para trazer isso? E como que a gente vai adotar isso também como estratégia de expansão? Não, não, não entendi mesmo.  
   
 

### 00:16:42

   
**Thiago Goncalves:** Perdão. Eu acho que a gente tem que ser amplo na questão da cultura e direcionado na na aplicação. Ah, eu acho que Mas a gente tá falando o contrário aqui, né? É, a gente tá falando que a gente direcionava na cultura, mas ampla na aplicação. É isso que a gente tá combinando, não é? Não, eu tô dizendo eh amplo na na aplicação, só que como que a gente vai garantir que eh o time vai começar a trabalhar nisso em Q3, no primeiro dia de Q3 vai ter alguém preocupado em colocar. Então, então não e o que eu estava pensando para isso era temos eh a referência do C, temos o starter e temos o conceito, não? que trasladar iso a cada squad. Tal vez o que podríamos fazer identificar em cada falando em alto, pensando em alto, perdón, eh, uma pessoa que pod como é envasador ou envasador para a mudar essas semanas do mês de junio que unos casos moito evidente porque a persoa que friky con tema deentes e tal e no outros tal vez como Aurelio falou ontem eh ser o especialist que está traballando con squad que dar ese soporte si prio squad a certa, mas identificar para cada uno 50 squads uma pessoa que va ser a que vai ter un pouco o mandato de você deveria dar o apoio acompanhar a todos durante estas quatro ou cinco semanas para poder arrancar o Q3 listos nível de o  
   
 

### 00:18:15

   
**Thiago Goncalves:** principal e e às vezes os spec se não tiver o principal n mais s ah spec é especialista É. Ah, ok. Ok. Não entendi. Entendia. Estamos falando mesmo, então. Então, estamos falando a mesma na prática. Estamos falando a mesma coisa. Isso que é estava pensando spec driven. E é isso que eu quero dizer que você é direcionado, porque assim, não adianta fazer um call amplo para tu, temos que implementar esse modelo. Se a gente não tiver alguém próximo, garantindo que a gente tá avançando na direção, entendeu? tem que entrar no critério de avaliação deles. Só não sei se quer continuar aí, não. A gente vai ficar um tempão não é porque aqui aqui é depois eu volto pra questão de métricas, mas só para trazer o nosso plano, né? Nosso plano é começar ter o Golide dia 1 do06, tá? Então vou começar daqui primeiro, mas o stacker kit, ter o anúncio e aí tem uma questão de pós rollout que é até deixei um pouquinho para depois nessa validação dos seguros que são outros user cas, mas só pra gente chegar até lá tem alguns fatores que vocês até acabaram de comentar, mas primeiro, eh, temos uma essa questão de refaturar comandos playing tesc.  
   
 

### 00:19:25

   
**Thiago Goncalves:** Então vocês viram que tinham só três comandos até ontem, anteontem. Ontem eram cinco, seis. Então a gente tentou simplificar e agora a gente vai refatorar para ter só três comandos, tá? Pra gente conseguir escalar. Tem também a questão do git hook coaltered by métricas. Então, eh, aqui nas métricas, uma das coisas que a gente acompanha além das de PR Cycle Time pro putitual de código de grado con gente a o nível de adoção, tá? 85% é dentro do Coc em Prodtech é 37%. Como a gente pega isso? Dentro do code climate tem um um parâmetro que se chama N tools, que aí basicamente vem ou copility ou o cloud. A gente tentou pegar por querter by com a assinatura do cloud, só que a gente teve alguns problemas de identificação. Perdone que interrompa eh mas eh doutros temas. Primeiro as métricas temos que repensar porque a discul é que cod clima talvez é a mellor fonte de verdade, então temos que comear. E logo o resto de temas de melorías do starter kit é perfecto, mas poderiamos facer hole mesmo con o estatus actual também tamén por fechar porque temos que fechar a a reunião.  
   
 

### 00:20:41

   
**Thiago Goncalves:** Eh, eh, então o que eu pediría a vocês és vamos a ter alls eh na semana próxima. Eh, por certo, eu não tenho a convocatoria, non sei se poderia conectar. Ah, se se eu posso vou a participar no Olga, senão vocês enemques, liderança de energia produtos podem liderar, não? Então, primeiro mensagem seria falando com Sério, falando com Ricardo, hemos tomado a decisão de que queremos mudar a forma de traballar todo o ciclo de produto design produto des moment e para que trar claro não temos aí unas semanas para preparar da mesma forma que mudamos o PI Planningemos unas semanas para preparar no planic próximas semanas no m de junio para que a comeo de podamos ter una nova forma de traballar explicar qual é o conceito o conceito da forma de traballar o que estamos falando agora queremos dar un salto una aceleração para ter un modelo un modelo en que en casos más básicos podamos ter full request 100% interven humana e nos casos de maioridade será diferente masicamente o conceito que eu falaba como vocês possam explicar melhor no En lugar de escribir linas de código directamente, o rol de humano é orquestar eh dosentes ao longo dese monitor de esa é mensar para todos os que quas ese desafío pela frente para começar a traballar manera no que como fore trsito a boa notícia que temos un traballando fortimos meses e crear que vai disponibilizar para todo o mundo e todo o mundo pode começar eh partindo de dessa base que logo podrá modificar ou poderá usar se eles preferem ter outras ferramentas, mas é disponibilizar para facilitar.  
   
 

### 00:22:43

   
**Thiago Goncalves:** Isso é un pouco o conceito, não? e danar un pouco iso. E em paralelo eu acho que temos outras duas tarefas que fazer ese inventario de os 50 squares, quais crios que son, quais achamos, perdón, que son os que podem ter maior dificultade. Non, non, é o número 5, 10, 15, que vendo a configuração do team ou perfil dos desenvolvedores pode ser un poco máis complexo para poder estar un poco máis pertos de squats e segundo a idea de identificar uma pessoa en cada squadro dando soporte a cada squadro podan ser os para facer ese ese papel de asador, de dinamizador para tratar de garantir que a comeo de todos os squats están pert para começar a trabalhar dessa maneira. Só mais um, só mais um ponto sobre ter a pessoa, a gente já pensou sobre el stats, então cada el de um squad seu responsável por garantir que todo mundo esteja utilizando. E o seu, só um segundo ponto que é o é um ponto de atenção. Eh, o Hing se é um plugin que fica na máquina do de então assim, na teoria qualquer coisa que a gente for atualizar, ajustar, melhorar, não é transparente. Então nós estamos ainda avaliando maneiras de solucionar isso porque já que a gente vai instalar agora, sempre vai estar em melhoria.  
   
 

### 00:24:05

   
**Thiago Goncalves:** Então só para você ficar cient melhorar para você mesmo mudar mandando mensagem. É manda mensagem. A gente até pensou em uma ferramenta de IT Ops nos ajudar a provisionar MDM que eles rodam lá. Non, todos os puntos eu concordo, mas para min son secundarios ao que é a mudança do outra forma de traballar, mudanza cultural, non? Eu focaría sobre todo iso porque o resto podemos ir evoluindo, irando o modelo e inclusive se poderá ter certos na parte de aplicativos máis críticos que van a repensar o starter kit e van a modificar, van a mudar e va a ser melor para ese tipo de aplicativos, no? Então vai ser un ecosistema que deberíamos disponibilizar da mesma forma que fazemos con com conras coisas, não? Talvez a gente acaba tendo dois ou três starter kits, dois ou três modelos para aplicação de o mais importante para mim agora provocar a mudaxa, a cultura, não que todo mundo ainda tenho que dedicar tempo as próximas semanas para fazer isso é a próximo par também acho que na próxima semana a gente tem que fechar o que a gente vai verificar, que acho que é importante a gente ter, né, a adoção e garantir que a gente pelo menos uns 90% de né?  
   
 

### 00:25:21

   
**Thiago Goncalves:** Seja, nós precisamos pensar as métricas estão já claras, a fonte de dados, que isso não está tá claro. E qual era outro tema? Eh, eu acho que da fonte eu tenho uma opinião super forte. Eu já mataria o Code Climate, o P request analyzer já tá resolvendo a maioria das coisas. a gente já tem um dash no site com algumas métricas padrões e aí eu peguei o prompt do Aurélio pra gente criar uma versão lá. Coordenem vocês, precisamos ter métricas e fonte de dados para as métricas. Acho que para mim o problema é até anterior a ferramenta. A gente já tá conseguindo eh taguear os requests de foris ou não? Tem uma, se a gente isso, o resto é sai funciona essa semana, né? entrando uma revolução análida e para o próximo na próxima semana eh poderíamos dedicar un pouco de tempo ao que est falando antes de entrar no pizer un update de arquitectura de autóic arquitectura de seguros desde o punto de vista de escalado. Quais são as perguntas para resolver? papel e capacity a gente precisa para preciso monitorar você mais um pouquinho aqui. Ya, mas que agora não tenho tempo porque temos com todo o time de BP. Aurélio, você a gente tá fazendo a gente uma pessoa do água que poderia fazer chegar no programa precisa de água e assim evita liberar mais uma leva, talvez de 15, 20, 15, 10 pessoas mais ou menos na no MCP do Redshift com CL. Você tem alguma recomendação? Quer que eu pergunte para alguém se gostaria que ter acesso a alguém que você acha que faz sentido? Eh, eu acho que revante primeiro para os teams de factory, não? Ah, daí já coloquei na lista e os perfis tipo Lucas enfin para seguros. Vou ver se eu consigo então levantar e liberar para todos os analíticos eh que estão trabalhando com a B, alguma coisa assim.  
   
 

### A transcrição foi encerrada após 00:28:16

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
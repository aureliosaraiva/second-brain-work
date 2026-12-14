# ð Observações  

 mai. 14, 2026

## \[Trust\] Daily

convidado [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com) [~~Henrique Luiz Sousa~~](mailto:henrique.sousa@creditas.com)

Anexos [\[Trust\] Daily](https://calendar.google.com/calendar/event?eid=M3BtcmE4bmtmb2plaTFwazlvMjdnN3E5dmhfMjAyNjA1MTRUMTMwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?usp=drive_web&tab=t.ermueokj4rtg) 

  
  

### Resumo

Reunião de alinhamento técnico definindo componentes de carregamento e estratégias para unificação de documentos de residência.  
  
**Implementação de tela carregamento**  
Decidiu-se pela implementação de uma tela de carregamento utilizando o efeito skeleton para gerenciar latências de processamento. Mensagens amigáveis surgirão caso o tempo de espera exceda 10 segundos.  
  
**Unificação e parametrização componentes**  
A equipe adotará um componente unificado e altamente parametrizável para processar diferentes tipos de comprovantes documentais. Ícones permanecerão padronizados sem necessidade de configuração externa para reduzir complexidade.  
  
**Estratégia de migração técnica**  
O planejamento para o back end for front end priorizará a criação simplificada de tarefas em etapa única. A abordagem confirmou a viabilidade da estratégia atual de migração faseada.

  

O que achou deste resumo? [Sim](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=true) ou [Não é útil](https://google.qualtrics.com/jfe/form/SV_4YkxrBAaiTVqYCi?isGoogler=false&isHelpful=false)?

  
  

### Próximas etapas

  - \[Gustavo Akira Uekita\] Calcular Latência: Fazer a média dos cálculos de latência do sistema. Enviar resultado encontrado para Erika Miwa Takahama.
  - \[Gustavo Akira Uekita\] Consultar Alcova: Conversar com Alcova sobre o componente de upload de arquivo. Confirmar ponto específico do Design System após retorno de férias.

  
  

### Detalhes

  - **Introdução da Tela de Carregamento para Comprovantes**: Gustavo Akira Uekita propôs a inclusão de uma tela de carregamento antes da tela de introdução para o envio de comprovantes de residência. A equipe discutiu a necessidade técnica dessa funcionalidade, visualizada no Figma, para processar informações antes que o usuário interaja com o fluxo principal ([00:00:00](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.xd0vce44a5eg)).
  - **Justificativa Técnica para o Carregamento**: Gustavo Akira Uekita explicou que o objetivo é permitir a criação do documento de identificação, caso a Business Unit não o envie, e garantir a flexibilidade de usar o mesmo componente para comprovante de renda e de residência. Essa abordagem permite realizar a consulta no back end antes da exibição da tela, garantindo que o tipo correto de documento seja tratado ([00:02:51](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.9doex59gjiy4)).
  - **Expectativa de Tempo e Transições**: Erika Miwa Takahama questionou sobre o tempo de processamento necessário para essa chamada. A equipe decidiu que, para execuções rápidas, utilizarão um efeito de transição do tipo \*skeleton\*. Caso o tempo de espera exceda 10 segundos, planejam implementar uma solução de carregamento mais robusta ou exibir uma mensagem de aviso ao usuário ([00:04:45](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.t8n356o3xv4p)).
  - **Unificação de Componentes de Documentos**: A equipe discutiu a estratégia de utilizar um componente único para comprovantes de renda e residência. Erika Miwa Takahama observou que o comprovante de renda pode exigir múltiplos envios, diferentemente da residência. Luiz Morais destacou que a unificação, com ajustes específicos para o tipo de documento, resulta em desenvolvimento mais rápido, manutenção barata e menor consumo de \*tokens\* ([00:05:36](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.3wldjeitt9ao)).
  - **Gerenciamento de Latência em Picos de Acesso**: Luiz Morais alertou que as chamadas possuem alta concorrência e que, em momentos de pico, a latência pode ser elevada. O grupo concordou que, em vez de deixar a tela em branco, o ideal é usar um \*skeleton\* ou um efeito de transição. Se a requisição ultrapassar 10 segundos, eles implementarão uma mensagem amigável para evitar que o usuário tente atualizar a página repetidamente ([00:07:37](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.xss9qp7ldsrf)).
  - **Status das Tarefas da Equipe**: Gustavo Akira Uekita informou que Thiago está finalizando a parte de biometria e assumirá o \*spike\* da funcionalidade de \*counting\*. Gustavo Akira Uekita continuará focado no \*spike\* do componente de comprovante de residência ([00:11:01](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.9uitawq9ey7e)).
  - **Análise de Migração de Repositório**: Luiz Morais compartilhou que, após conversar com um colega sobre a migração de um repositório legado, concluiu que a abordagem da equipe está correta. O plano de migração, estruturado em fases, é semelhante ao que eles estão aplicando, confirmando que a estratégia atual é a mais viável ([00:12:24](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.xx9ecvvkshyo)).
  - **Progresso do Spike do Back End for Front End**: Luiz Morais reportou que está finalizando o \*spike\* de migração do Back End for Front End (BFF), utilizando um \*plugin\* para auxiliar no planejamento e \*brainstorming\*. A expectativa é concluir os planos de migração sem contratempos, avaliando desde opções de \*big bang\* até refatorações estruturadas ([00:13:55](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.2fosknrefnv8)).
  - **Desenvolvimento do Componente de Residência**: Gustavo Akira Uekita está mapeando os componentes necessários e padrões de \*input\* para o comprovante de residência. Foi identificado que o componente de arquivo não está padronizado no \*design system\* atual da Creditas, e a equipe planeja investigar internamente se devem criar um componente próprio ou seguir as práticas existentes, possivelmente consultando Alcova sobre o tema ([00:15:26](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.7dytoxgfwj1y)).
  - **Parametrização de Componentes**: Luiz Morais e Gustavo Akira Uekita discutiram a importância de tornar os componentes parametrizáveis nesta fase inicial para facilitar manutenções futuras. A ideia é permitir que a Business Unit envie parâmetros que alterem textos e comportamentos conforme a necessidade, evitando a refatoração do contrato futuramente ([00:18:33](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.c7ckeds80h8c)).
  - **Definições de Interface e Parametrização**: Erika Miwa Takahama confirmou que os elementos que devem ser parametrizáveis incluem textos de introdução, \*labels\* de botões de sucesso, o modal de orientações sobre como enviar o documento e o indicador de progresso (\*stepper\*). Foi decidido que os ícones, por serem genéricos, não precisarão de parametrização externa para evitar complexidade, mantendo o padrão atual ([00:20:47](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.ez0wmdjimm83)).
  - **Cálculo de Tempo e Finalização**: Gustavo Akira Uekita planeja utilizar o tempo médio de processamento do documento, adicionando uma margem de 10 segundos para definir o comportamento de espera. Luiz Morais sugeriu simplificar a migração criando as tarefas em uma única etapa, visto que se trata de uma criação nova e não de uma migração complexa, o que otimizará o tempo de desenvolvimento ([00:24:22](https://docs.google.com/document/d/1biEOibE-vLRte-o4JpDRS9ZmUSEOPF-L2ebPSEx2OaM/edit?ouid=108913238464406425154#heading=h.w53oc1gfm5c2)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=g_AVwBeoA_8GhByBb2doDxIYOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 14 de mai. de 2026

## \[Trust\] Daily - Transcrição

### 00:00:00

   
**Erika Miwa Takahama:** Bom dia. Tudo bom?  
**Gustavo Akira Uekita:** Bom,  
**Erika Miwa Takahama:** Bom. Nossa, tô cansada já. Semana pode acabar, eu aceito.  
**Gustavo Akira Uekita:** já também Já tô assim, tipo, que se a cabre. Nossa,  
**Erika Miwa Takahama:** Também tá difícil.  
**Gustavo Akira Uekita:** nossa  
**Erika Miwa Takahama:** Tá difícil essa semana.  
**Gustavo Akira Uekita:** senhora.  
**Erika Miwa Takahama:** Sim, já pedi na régua. Semana que vai ter pure.  
**Gustavo Akira Uekita:** Ah, se eu não te vem ter o Thiago tá aí também. Deixa eu ver.  
**Erika Miwa Takahama:** É terça que vocês foram aqui. Quarta.  
**Gustavo Akira Uekita:** É terça e quarta.  
**Erika Miwa Takahama:** Quarta, tá? Terça e  
**Gustavo Akira Uekita:** E  
**Erika Miwa Takahama:** quarta.  
**Gustavo Akira Uekita:** sen aqui a gente fazendo spa, a gente fazendo as coisas, eu calculando falando assim: "Nossa senhora, Jesus Cristo." Ah,  
**Erika Miwa Takahama:** Socorro, Deus.  
**Gustavo Akira Uekita:** socor Deus. Ah, falando isso,  
**Erika Miwa Takahama:** É.  
**Gustavo Akira Uekita:** será que teria muito problema eu colocar uma uma tela tipo de loading rápido antes de apresentar tela de  
   
 

### 00:02:51

   
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** introdução de comprovante de residência?  
**Erika Miwa Takahama:** ah, não, não. Calma. Tô, tô brincando. Eu tô, deixa eu ver aqui que eu nem lembro mais qual de residência. Já foi anos atrás assim que eu já nem sei mais. Eh, antes daquela tela de  
**Gustavo Akira Uekita:** Ai daqu tecnicamente a tela de  
**Erika Miwa Takahama:** introdução,  
**Gustavo Akira Uekita:** processamento inteiro quase que é a tela de que eu tô vendo aqui no  
**Erika Miwa Takahama:** tá?  
**Gustavo Akira Uekita:** no Figma, né?  
**Erika Miwa Takahama:** Aham.  
**Gustavo Akira Uekita:** Tem esse cara aqui, né?  
**Erika Miwa Takahama:** Aham.  
**Gustavo Akira Uekita:** que é a tela que basicamente o cliente faz tudo quase.  
**Erika Miwa Takahama:** É, é uma só. É antes  
**Gustavo Akira Uekita:** Eh, aí o que que acontece? Eh, uma, eu queria colocar uma tela de de carregamento antes dela,  
**Erika Miwa Takahama:** dela.  
**Gustavo Akira Uekita:** só por dois motivos. Eh, um para eu criar, caso a BU não mandar um doid, a gente criar o doid para BU e a gente apresentar esse a tela depois disso e também pra gente ter flexibilidade,  
   
 

### 00:03:48

   
**Erika Miwa Takahama:** M.  
**Gustavo Akira Uekita:** porque, por exemplo, no mesmo componente a gente poder fazer tanto tanto comprovante de renda quanto comprovante de residência, só mudando pelo que a gente pegar do back end.  
**Erika Miwa Takahama:** Ah, e fazer essa consulta  
**Gustavo Akira Uekita:** Isso. Por quê?  
**Erika Miwa Takahama:** antes.  
**Gustavo Akira Uekita:** Porque aí eu construo a tela de introdução, a tela de introdução, né, que é a tela de processamento inteiro.  
**Erika Miwa Takahama:** Uhum.  
**Gustavo Akira Uekita:** A partir daí,  
**Erika Miwa Takahama:** Tá. É, é,  
**Gustavo Akira Uekita:** né?  
**Erika Miwa Takahama:** é  
**Gustavo Akira Uekita:** Ah, não tem que ser demorado não,  
**Erika Miwa Takahama:** demorado.  
**Gustavo Akira Uekita:** porque ã você vai ter que fazer e a gente, o que que a gente vai fazer? Normalmente vai ser um get, mas assim em momentos de em se a Bea mandar o o como se fala? Tá be mandar o tipo de de caraca eu esqueci o nome. Se ela mandar não mandar o doy ID,  
**Erika Miwa Takahama:** Per acabou de falar.  
**Gustavo Akira Uekita:** a gente vai ter que criar aí realmente seria um pouquinho mais  
**Erika Miwa Takahama:** É quanto  
   
 

### 00:04:45

   
**Gustavo Akira Uekita:** demorado.  
**Erika Miwa Takahama:** tempo?  
**Gustavo Akira Uekita:** Uma pergunta. Eu vou eu vou fazer a média. da que a gente tem esses esses cálculos aí eu já te mando  
**Erika Miwa Takahama:** Tá,  
**Luiz Morais:** Acho melhor  
**Erika Miwa Takahama:** tá. É porque isso para mim impacta,  
**Gustavo Akira Uekita:** depois.  
**Erika Miwa Takahama:** tá? Eh, porque eu acho que se for rápido, a gente pode fazer o comportamento de skeleton e aí a gente como se a tela tivesse carregando  
**Gustavo Akira Uekita:** Hum.  
**Erika Miwa Takahama:** e aí já poderia ser o load,  
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** mas se for algo demorado de tipo mais de 10 segundos assim, aí acho que a gente tem que pensar talvez no loading load de verdade assim. Eh,  
**Gustavo Akira Uekita:** All  
**Erika Miwa Takahama:** mas eu fiquei até confusa que eu acho que isso vale, não sei se vale falar com orquestração,  
**Gustavo Akira Uekita:** right.  
**Erika Miwa Takahama:** eh, porque essas telas intermediárias entre o componente e o outro é da orquestração, né? Não é nossa, assim, é que você tá falando pra gente ter como segurança assim, mas eu também não sei se eles vão ter alguma coisa entre as  
   
 

### 00:05:36

   
**Gustavo Akira Uekita:** É, é por causa que é é pra gente ter pra gente primeiro fazer as a questão dessas mudanças  
**Erika Miwa Takahama:** transições.  
**Gustavo Akira Uekita:** de tel de tela, né, entre comprovante de renda, residência, porque é o que que é a ideia da equipe? A gente vai fazer com que o comprovante de renda, né, residência seja no mesmo componente chamado e a gente vai fazer como se ele fosse de documentos não estruturados.  
**Erika Miwa Takahama:** Mhm.  
**Gustavo Akira Uekita:** Então, a gente precisa ter, a gente precisa saber que tipo de documento a gente tá lidando primeiro antes de a gente realmente mostrar a tela, senão a gente vai mostrar uma tela errado, por  
**Erika Miwa Takahama:** Mas é só uma dúvida sobre isso. Ai,  
**Gustavo Akira Uekita:** exemplo.  
**Erika Miwa Takahama:** tem tanta coisa, né? Eh, a estrutura da página é a mesma página pro se for renda ou residência?  
**Gustavo Akira Uekita:** Ela pode mudar de acordo com o que precisar, né? Tipo, se ela, se a gente souber o tipo de documento que for feito, a gente pode chamar uma tela diferente ou ter a mesma tela. Tanto faz. Depende muito como vai ser a tela de residência de de renda, por exemplo.  
   
 

### 00:06:44

   
**Gustavo Akira Uekita:** Mas isso é  
**Erika Miwa Takahama:** Tá. Eh,  
**Gustavo Akira Uekita:** valeável.  
**Erika Miwa Takahama:** é porque a gente descobriu, a gente sabia isso, né? Só que a gente não tava muito adentro eh no de renda, é que de renda não envia só um comprovante, ele envia vários. Então pode ser de vários de alguns de renda variável, outros de renda eh estável. Então, tipo, o componente de anexar vai ter que mudar, vai ser um pouco diferente de residência, ele vai ter que aceitar múltiplos envios. Eh, e isso acaba sendo uma experiência diferente, né, de certa forma,  
**Gustavo Akira Uekita:** Ah, sim. Mas não não tem problema nesse sentido,  
**Erika Miwa Takahama:** tá?  
**Gustavo Akira Uekita:** porque a gente sabendo o tipo de documento que a gente vai ter que capturar, a gente pode fazer esses tipo de mudança.  
**Luiz Morais:** uma lista de um e uma lista de vai mais que um.  
**Gustavo Akira Uekita:** Exato. Eh,  
**Erika Miwa Takahama:** Ч.  
**Gustavo Akira Uekita:** isso não é isso não é  
**Luiz Morais:** Quanto mais a gente aproveitar,  
**Gustavo Akira Uekita:** dificuldade.  
**Luiz Morais:** Érica, mais a gente tem desenvolvimento rápido, manutenção mais barata, entendeu?  
   
 

### 00:07:37

   
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Quanto mais o a diferença for só em uma área mais central da experiência ali e todo o resto fta, raider, renderização da página, a gente aproveitar a rapidez, a gente ganha tem um muitas vantagens mesmo o quadro fica menor e a consegue entender  
**Erika Miwa Takahama:** Boa. Ótimo.  
**Luiz Morais:** mais rapidamente, consumindo menos tokens. Então é n vantagens  
**Erika Miwa Takahama:** Tá ótimo. Eh,  
**Gustavo Akira Uekita:** Sim,  
**Erika Miwa Takahama:** agora voltando pro papo do da tela de loading antes de eu começar o componente,  
**Luiz Morais:** aqui.  
**Erika Miwa Takahama:** é cinco nessas chamadas que você tá falando,  
**Gustavo Akira Uekita:** sim,  
**Erika Miwa Takahama:** tá? Ah, tá.  
**Gustavo Akira Uekita:** é tudo cinco.  
**Erika Miwa Takahama:** Ufa\! Tá,  
**Gustavo Akira Uekita:** Não tem nada que a gente manda um evento,  
**Erika Miwa Takahama:** tá beleza.  
**Gustavo Akira Uekita:** etc.  
**Luiz Morais:** Patência alta aí. Então é é melhor já pensar num novo,  
**Gustavo Akira Uekita:** É, tem tem a tendência é não ser tanto tempo,  
**Luiz Morais:** porque  
**Gustavo Akira Uekita:** mas pode ser que em períodos de pico tenha tenha uma latência  
**Luiz Morais:** é um é um caminho crítico,  
   
 

### 00:08:26

   
**Gustavo Akira Uekita:** maior.  
**Erika Miwa Takahama:** Так.  
**Luiz Morais:** um end point com alta concorrência, então é bom já considerar, não vai ter sempre a latência alta, latência mé,  
**Gustavo Akira Uekita:** Não. Sim,  
**Luiz Morais:** mas podecular ter um load  
**Gustavo Akira Uekita:** sim, sim, sim. Eh, pode ser que ultrapasse 10 segundos se tiver um uma massa muito crítica, por exemplo, tiver um tiver um pico muito  
**Luiz Morais:** É, segundos não tendo load no cliente, o o usuário vai ficar tocando, arrastando,  
**Gustavo Akira Uekita:** alto.  
**Luiz Morais:** puxando a tela de novo, atualizando para ver se travou e aí vai as outras requisições.  
**Erika Miwa Takahama:** Então,  
**Luiz Morais:** Vamos  
**Erika Miwa Takahama:** mas a gente conseguiria fazer uma regrinha de tipo passou de 10 segundos,  
**Luiz Morais:** l  
**Erika Miwa Takahama:** a gente dá uma mensagem para alguma coisa?  
**Luiz Morais:** pode  
**Gustavo Akira Uekita:** Ah, pode também.  
**Luiz Morais:** também.  
**Gustavo Akira Uekita:** A gente a gente pode fazer o cálculo dos segundos que a gente tá passando das requisições e a gente fazer alguma coisa nesse sentido. A gente pode estar só set time out lá, tipo, daí só tô brincando. A gente dá um set time out e espera 10 segundos.  
   
 

### 00:09:21

   
**Gustavo Akira Uekita:** Caso não tenha, caso tenha conseguido já fazer a requisição, a gente dá um clean.  
**Erika Miwa Takahama:** Uhum. Eh, é porque um ponto que eu sempre falo para pro Gui, assim, por exemplo, é que a nossa experiência hoje ela tem muito loading, muito loading. Parece que a gente para em todo momento para ter loading, assim, todo lugar. E aí isso me incomoda muito. E aí eu eu perguntei isso para, tipo, tentar parecer como se essa experiência de chamada fosse mais simples, né, tipo mais fluída.  
**Luiz Morais:** M.  
**Erika Miwa Takahama:** E aí,  
**Gustavo Akira Uekita:** M.  
**Erika Miwa Takahama:** caso realmente demore, aí sim a gente pode mostrar um loading de que, tipo, tá levando mais tempo aqui,  
**Gustavo Akira Uekita:** M.  
**Erika Miwa Takahama:** eh, e precisamos de mais rodar alguma coisa aqui por trás, sabe? Mas se for rápido e só passar um skeletron já for, para mim é o melhor assim, sabe?  
**Luiz Morais:** pode criar um efeito de transição para ter o load e aí já fica mais fácil,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** quebra um pouco mais o load, é porque realmente a gente faz muita chamada externa, então a gente só tem essas opções.  
   
 

### 00:10:20

   
**Luiz Morais:** Ou a gente deixa sem nada, sem feedback, a tela branca é uma opção ruim. Ou a gente load com algum outro efeito de transição. É, no efeito de transição, não sei. Popup, não. Popup acho que é horrível, né? Mas alguma coisa que eh que  
**Gustavo Akira Uekita:** ruim. Eh, a gente mantém um skeleton mesmo.  
**Luiz Morais:** traz  
**Gustavo Akira Uekita:** Pode ser.  
**Erika Miwa Takahama:** Eh, acho que pode funcionar.  
**Gustavo Akira Uekita:** Não tem problema não. Qualquer coisa,  
**Erika Miwa Takahama:** Posso entrar aqui?  
**Gustavo Akira Uekita:** passou de 10 segundos, a gente fala assim: "Sentimos muito e estamos avisando,  
**Luiz Morais:** ótimo. É ótimo. Perfeito.  
**Gustavo Akira Uekita:** estamos com fluxo maior, não sei." Aí a gente pensa numa mensagem pro  
**Luiz Morais:** É bem melhor do que o loading já,  
**Erika Miwa Takahama:** É,  
**Luiz Morais:** né?  
**Erika Miwa Takahama:** já de cara assim, antes de começar já tem load de novo.  
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** Gente,  
**Luiz Morais:** Load load. Load.  
**Erika Miwa Takahama:** já vai ter load lá no final.  
   
 

### 00:11:01

   
**Luiz Morais:** Parece que o negócio é lento. Trava. Internet tive um monte de gatilhos  
**Erika Miwa Takahama:** É exato. f\*\*\*,  
**Luiz Morais:** horríveis  
**Erika Miwa Takahama:** f\*\*\*. Será que a galera vem?  
**Gustavo Akira Uekita:** Eh, eu sei que o Henrique, o Thiago não vem. Eh,  
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** opa.  
**Luiz Morais:** aqui.  
**Gustavo Akira Uekita:** Eu acho que o Gui também não vem, então bora conversar dele.  
**Erika Miwa Takahama:** bora.  
**Luiz Morais:** Bora.  
**Gustavo Akira Uekita:** É o Thaago,  
**Luiz Morais:** Eh,  
**Gustavo Akira Uekita:** o Thiago tá terminando essa parte de bio e a gente ele também vai pegar a minha, o spike que eu tava fazendo lá do da cotining, a gente viu alguns pontos a serem mudados e ele o Thiago vai ficar responsável por isso. Enquanto eu tô fazendo a parte do spike do comprovante residência.  
**Luiz Morais:** Boa. Ontem depois da do refining, eu tive um calonatan, ele fez a migração do de contracts para um novo monorrep. Eh, e aí puxei esse papo com ele só para a gente ver os desafios que eles enfrentaram, como eles já terminaram, né, quais foram as abordagens que eles utilizaram, ferramentas, etc., para ver se a gente poderia aproveitar alguma coisa aqui.  
   
 

### 00:12:24

   
**Luiz Morais:** Eh, eles migraram só uma tela pequena, legada, então foi um a diferença foi um pouco diferente da nossa, foi uma coisa mais rápida, rápida, entre aspas, demorou duas semanas. Eh, os desafios que eles enfrentaram foi eh igual o nosso de refaturação da estrutura, principal desafio deles falaram que foi isso também parecido com o nosso. Eh, e aí sdei também se eles tinham usado alguma coisa diferente, mas não foi, foi na mesma linha, né? foi só Open Code, cloud code mesmo, nenhuma ferramenta diferente de IA, só prompt mesmo. Eh, e a inclusive o plano de imigração que eles criaram foi bem semelhante ao nosso. Eh, tiveram até um plano de imigração que na prática lá eu dei com a lista de tesques e as especificações, foi muito semelhar ao nosso. O dele foi em três, foi em oito fases. Eh, o nosso para cada uma tem o dobro, que são dois apps, né? A gente e criou mais fases de documentação, de dashboard, por isso a gente tem tesques a mais que nós quebramos também a primeira do generate lá em três fases para paralelismo, mas o resto foi totalmente praticamente igual. Então, resumindo, sem muitas novidades, ah, a gente acho que, ao meu ver, segue essa abordagem que a gente tá indo.  
   
 

### 00:13:55

   
**Luiz Morais:** Eh, depois disso, retornei para o spike de migração do BFF. Acredito que hoje eu termino, tô usando uma plugin super poers que o Henrique disse que viu o pessoal usando em outra outras squads. Eu tô achando ele bem interessante. Quem quiser usar também, ele é fácil de instalar. Tá? E tem várias skills já de brastorming, de planning, de de várias outras coisas que eu não lembro de cabeça, mas são muita coisa mesmo. Tô usando até o GPT para me ajudar a saber qual eh skill, qual comando eu utilizo. Até agora eu só fiz o brace também que tá bem, eu achei bem razoável, aí depois eu vou compartilhando com vocês para resumir e encerrar aqui. É isso. Vou até a próxima dele. Vou ficar nesse spike aí. Não havendo contratempos, eu acredito que eu já finalizo um uns dois ou três planos de migração aí, desde aquele mais rápido, como Aurel falou, já um big bang trazendo tudo e só resolvendo as os conflitos de tendências para uma opção já refatorando com a estrutura do projeto. É isso.  
**Gustavo Akira Uekita:** Beleza. Boa. Eh, da minha parte, eu tô fazendo ainda o spike do componente de residência no repositório customer jour.  
   
 

### 00:15:26

   
**Gustavo Akira Uekita:** Já tô anotando todos os componentes que a gente vai ter que criar, todas as telas. Já vi mais ou menos como vai, como são os padrões de input também. Eh, infelizmente eu acho que a gente vai ter que criar o de file na mão por pelas pelas nuances que ele tem, né, as peculiaridades que ele tem. E também porque eu não vi nenhum padrão lá no nosso design system. Acreditos para isso?  
**Luiz Morais:** Nu, acreditas. Eh, tu achou alguma coisa?  
**Gustavo Akira Uekita:** Não. Sim. Eu por isso mesmo no design system eu não encontrei.  
**Luiz Morais:** Ah, encontrou,  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** é que o my ele é usado só para portal de operações,  
**Luiz Morais:** né?  
**Erika Miwa Takahama:** tá? Não é pros componentes,  
**Gustavo Akira Uekita:** sim,  
**Erika Miwa Takahama:** é, é, tem que ser o o Greenstone, né, que a gente chama  
**Gustavo Akira Uekita:** sim. Que é o design system. E o a gente tem o link do design system aqui para eu ver se eu  
**Erika Miwa Takahama:** geralmente.  
**Gustavo Akira Uekita:** consigo mostrar para vocês aqui,  
**Luiz Morais:** É, como é muita criação, vai ser muito importante olhar o ele já tem  
   
 

### 00:16:25

   
**Gustavo Akira Uekita:** ó. Esse aqui é o design  
**Luiz Morais:** replicar.  
**Gustavo Akira Uekita:** system.  
**Erika Miwa Takahama:** os outros componentes. Eu acho que já tá usando esse daí certinho.  
**Gustavo Akira Uekita:** Sim. Eh, a única questão é do do Nossa, é que tipo os inputs aqui você vai ver que não tem nenhum exemplo de file,  
**Erika Miwa Takahama:** Ah,  
**Gustavo Akira Uekita:** vendo?  
**Erika Miwa Takahama:** mas esse daí realmente eu acho que ele não tá componizado no design system.  
**Gustavo Akira Uekita:** E eu fui, eu tô pesquisando ainda, mas eu não encontrei nenhum exemplo que seja padronizado na Creditas,  
**Erika Miwa Takahama:** Eh,  
**Gustavo Akira Uekita:** né? Tipo, como um componente Creditas no React. Eu só encontrei, por exemplo, auto que fez uma implementação deles.  
**Erika Miwa Takahama:** é, mas eu acho que só vai ser assim mesmo, porque esse design system não é atualizado no código há um bom tempo.  
**Luiz Morais:** É,  
**Erika Miwa Takahama:** Boa.  
**Luiz Morais:** o Mateus falou que tava considerando ele quase legado,  
**Gustavo Akira Uekita:** Да.  
**Luiz Morais:** tava tendo dificuldade de de integrar o orquestrado lugar novo.  
**Erika Miwa Takahama:** Eh, eu não sei se a gente tem alguma coisa de upload aí, mas se tiver também, eu acho que é já é um padrão antigo  
   
 

### 00:17:34

   
**Gustavo Akira Uekita:** Ah,  
**Erika Miwa Takahama:** também,  
**Gustavo Akira Uekita:** do jeito que a gente muda bastante os padrões de frontend,  
**Erika Miwa Takahama:** né? Mas realmente esse esse componente ele foi usado dentro do app,  
**Gustavo Akira Uekita:** costume.  
**Erika Miwa Takahama:** se não me engano. Eh,  
**Gustavo Akira Uekita:** Sim.  
**Erika Miwa Takahama:** e aí agora eu não lembro qual que era o fluxo, mas eu posso pegar as telas aqui se ajudar.  
**Gustavo Akira Uekita:** É, é que eu tô procurando os as questões web mesmo, que tecnicamente a gente tem que usar os componentes web, porque a gente não pode pegar do appatibilidade também e também  
**Erika Miwa Takahama:** É, mas eu acho que também não componentizado,  
**Gustavo Akira Uekita:** porque é também  
**Erika Miwa Takahama:** então, no app, então também não me preocuparia com isso.  
**Gustavo Akira Uekita:** eu também acho que não tá eh como são coisas bem específicas, né? E normalmente a gente tem SDK para isso no web. Eu acho que o pessoal nem se preocupou muito com essa parte. Eu vou conversar com o Alcova quando ele voltar de férias também para ter certeza sobre esse ponto. Mas enquanto isso eu vou escrevendo os outros componentes que já existem.  
   
 

### 00:18:33

   
**Gustavo Akira Uekita:** Tem muita coisa que já tá pronta. Então, a gente vai utilizar tudo que o Credit o I já já tem e criar pouquíssimas coisas e é pouquíssimo se for criar mesmo, que é só esse input e usar o resto que já existe. E também e as coisas normais de desenvolvimento como feedback, page, essas coisas.  
**Luiz Morais:** Inclusive, vale pensar se já já vai colocar opções do do de quem nos chamar passar algum conteúdo, alguma flag além de quero exibir isso, não quero exibir aquilo, a mensagem que era dessa forma, porque agora é um momento que fica bem barato fazer isso, quase de graça, só passar, aceitar mais uma props e usar ela.  
**Gustavo Akira Uekita:** É que aí a Érica tem que pensar onde a gente colocar esses textos ou se a  
**Luiz Morais:** qualquer coisa criar e deixar a a  
**Erika Miwa Takahama:** É,  
**Luiz Morais:** critério  
**Erika Miwa Takahama:** eu acho que deixar não tem como, perdão,  
**Luiz Morais:** utilizando,  
**Gustavo Akira Uekita:** Ah.  
**Luiz Morais:** né? A gente já e perfeito,  
**Erika Miwa Takahama:** é só deixar parametrizável.  
**Luiz Morais:** a gente já deixa parametrizado e a gente usa, recebe o parâmetro, pode por agora receber zero parâmetro, mas já tá lá a porta e futuramente não precisa refaturar mais o contrato de  
   
 

### 00:19:45

   
**Gustavo Akira Uekita:** Uhum. Tá assim.  
**Luiz Morais:** mini  
**Gustavo Akira Uekita:** Aí a gente vai deixar ele personalizar tudo, tipo texto de bullet ou se vai ser em relação  
**Luiz Morais:** eu acho que a gente recebe um um alguma props ali onde a pessoa,  
**Gustavo Akira Uekita:** lá.  
**Luiz Morais:** o quem nos chama pode passar parâmetros e por enquanto a gente deixa dessa forma. Futuramente, havendo necessidade de parametrizar algum ponto, aí a gente usa esse esse caminho  
**Gustavo Akira Uekita:** Ah, não. Sim, sim. Eu, esse ponto eu concordo,  
**Luiz Morais:** aí.  
**Gustavo Akira Uekita:** mas é só a questão de o que que a gente vai deixar parametrizável, porque assim, os bullet points, por exemplo, são dicas que que a gente dá pro cliente para ele fazer a captura, né?  
**Luiz Morais:** Só mensagem de sucesso, mensagem de bem-vindo, sei lá,  
**Erika Miwa Takahama:** É,  
**Luiz Morais:** alguma coisa assim.  
**Gustavo Akira Uekita:** Eh,  
**Erika Miwa Takahama:** eu eu deixei mapeado no Figma o que que deveria ser parametrizável, que é literalmente só a introdução, os textos introdução e os textos e a label do botão da tela final de sucesso Isso,  
**Gustavo Akira Uekita:** então esse cop é esse aqui.  
   
 

### 00:20:47

   
**Gustavo Akira Uekita:** Beleza?  
**Erika Miwa Takahama:** exato.  
**Gustavo Akira Uekita:** Então, tudo que tiver aqui dentro pode a B pode mudar.  
**Erika Miwa Takahama:** Ah, na verdade tem outro também, perdão. Tem esse daqui, eu acabei de lembrar que é esse modal que abre quando eh clica em como enviar  
**Gustavo Akira Uekita:** Opa.  
**Erika Miwa Takahama:** o como deve ser o comprovante. Acho que esse é bom também de deixar parametrizável, porque as regras pode mudar, por exemplo, quando for para home e precisar de outros comprovantes diferentes,  
**Gustavo Akira Uekita:** Uhum.  
**Erika Miwa Takahama:** né?  
**Gustavo Akira Uekita:** Ah, então isso vai ser de acordo. Então o que que a gente vai poder mudar é o guideline, os os textinhos e o stepper que ele vai o stepper que é  
**Erika Miwa Takahama:** textinhos.  
**Gustavo Akira Uekita:** parametrizável também,  
**Erika Miwa Takahama:** É verdade.  
**Gustavo Akira Uekita:** que vai ser visível ou não visível.  
**Erika Miwa Takahama:** É aí na tela de sucesso também,  
**Gustavo Akira Uekita:** Beleza?  
**Erika Miwa Takahama:** tá? Eh, opa, eita, travou aqui. Tá sucesso.  
**Gustavo Akira Uekita:** Tá de sucesso assim.  
   
 

### 00:21:34

   
**Erika Miwa Takahama:** Eh, o texto também ser parametrizável e a label do botão.  
**Gustavo Akira Uekita:** Tá. Tá. Lembra do botão  
**Erika Miwa Takahama:** Acho que até esse texto embaixo também,  
**Gustavo Akira Uekita:** aqui.  
**Erika Miwa Takahama:** né? Deixa eu a coisa melhor  
**Gustavo Akira Uekita:** Tá, tá bom. Não é o fim do mundo,  
**Erika Miwa Takahama:** aqui.  
**Gustavo Akira Uekita:** não. É só uma questão de que a gente vai ter que deixar os parâmetros tudo pronto e na hora que a gente for exibir a tela, a gente tem um texto padrão e se tiver o texto enviado pela BU, a gente usa o da BU. Beleza,  
**Erika Miwa Takahama:** Exato.  
**Gustavo Akira Uekita:** é o de menos. O problema seria se a gente tivesse uma mudança de comportamentos de acordo com o de acordo com que a B mandasse.  
**Erika Miwa Takahama:** Não,  
**Luiz Morais:** O que é  
**Erika Miwa Takahama:** só texto  
**Gustavo Akira Uekita:** Beleza?  
**Erika Miwa Takahama:** mesmo.  
**Gustavo Akira Uekita:** Então aqui o texto, os ícones a gente não vai deixar eles mudarem, né?  
**Erika Miwa Takahama:** Putz.  
   
 

### 00:22:29

   
**Erika Miwa Takahama:** É porque eu deixei o ícone bem genérico agora, então eu acho que  
**Gustavo Akira Uekita:** Não.  
**Erika Miwa Takahama:** não.  
**Gustavo Akira Uekita:** Beleza. Então, por enquanto, os ícones não vão ser eh  
**Erika Miwa Takahama:** Custaria muito deixar que a gente já deixa de tipo  
**Gustavo Akira Uekita:** é que aí é é que aí a gente teria que fazer uma um deparo, né,  
**Erika Miwa Takahama:** só  
**Gustavo Akira Uekita:** do que a BU fosse mandar ou ou ela teria que mandar o ícone  
**Luiz Morais:** é ícone.  
**Gustavo Akira Uekita:** mesmo.  
**Luiz Morais:** Aí a gente pode perder o controle que pode mandar um ícone, o ícone vai vir como arquivo, aí pode ter compatibilidade,  
**Gustavo Akira Uekita:** É.  
**Luiz Morais:** ficar aquele quadradinho ele aparecer o ícone, entendeu? é um pouco  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** mais  
**Erika Miwa Takahama:** um ter ícone ou não ter ícone.  
**Gustavo Akira Uekita:** pode ser isso daí.  
**Erika Miwa Takahama:** que o ícone tá bem genérico  
**Luiz Morais:** ou uma lista de opções,  
**Gustavo Akira Uekita:** Pode  
**Luiz Morais:** mas na lista de opções é mais difícil porque a gente teria que adivinhar que eles  
**Erika Miwa Takahama:** assim.  
**Gustavo Akira Uekita:** sim, mas ter ou não ter ícone é bem possível.  
   
 

### 00:23:20

   
**Gustavo Akira Uekita:** Isso aí não tem problema não,  
**Erika Miwa Takahama:** Pode ser.  
**Gustavo Akira Uekita:** a gente pode colocar tipo is aí nas em todas as  
**Erika Miwa Takahama:** Então só isso mesmo.  
**Gustavo Akira Uekita:** telas, por exemplo, a gente tem o eh se o ícone é visível ou não em todas as telas ou só na tela de  
**Erika Miwa Takahama:** Esse tá só na tela de sucesso.  
**Gustavo Akira Uekita:** sucesso.  
**Erika Miwa Takahama:** O de feedback de erro. Não, não, não dá pra gente tirar,  
**Gustavo Akira Uekita:** Beleza? Então a os textos da tela de erro também podem mudar ou só ter tela de  
**Erika Miwa Takahama:** não. Eh,  
**Gustavo Akira Uekita:** sucesso?  
**Erika Miwa Takahama:** vamos deixar do jeito que que tá mesmo.  
**Gustavo Akira Uekita:** Beleza? Então,  
**Erika Miwa Takahama:** M.  
**Gustavo Akira Uekita:** as mudanças podem ser na tela de na tela de processamento, né, que é a tela principal, nas telas de nas telas sucesso, ou seja, aqui, mas as telas de erro se mantém e também as a tela de podo, beleza? Tela de loading aqui do meio. Beleza, sem problemas. Ah, sim.  
   
 

### 00:24:22

   
**Gustavo Akira Uekita:** É o progress bar. Só  
**Erika Miwa Takahama:** É, é aquele  
**Gustavo Akira Uekita:** aqui. Eu eu tô pensando realmente em pegar o o tempo médio e adicionar uns 10 segundos para ter um para ter a diferença, né? Pra gente não perder. Exato. Exato. É melhor a gente dar um um tempo a maior pro cliente ele achar que terminamos antes do que eh dar um tempo menor e o cliente achar que ele tá sendo e demora mais. Ah, mas assim, aquela época do load infinito era porque a gente não fazia menor ideia de quanto tempo biometria demorava. A gente só chutava na época. A gente falou assim: "Gente, a gente não tem muita noção de como funciona a biometria mesmo. Deixa assim. Mas e também por causa que a gente não tinha eh pessoas relacionadas a design, então a gente meio que fez de cabeça biometria, documentoscopia já teve tela por causa do consignado, etc. Mas biometria foi mais livre. Yeah. Bike também. E a gente vê o tempo médio de de de demora do comprov de OCR, né, para checar que tipo de comprovante foi enviado.  
   
 

### 00:26:13

   
**Gustavo Akira Uekita:** Eh, isso pode ser bem variável também por causa do quantas quantas páginas tem o documento, etc. que comprovante de renda pode ser tipo um um um uma página quanto pode ser 300 bancadas da pessoa, mas isso aí a gente se preocupa  
**Erika Miwa Takahama:** Mas é isso, é,  
**Gustavo Akira Uekita:** depois.  
**Erika Miwa Takahama:** a gente discute depois, eh, se você conseguir pegar só um pouco da média e eh a gente fala mais sobre  
**Gustavo Akira Uekita:** Beleza?  
**Erika Miwa Takahama:** isso.  
**Gustavo Akira Uekita:** Mais algum ponto, pessoal?  
**Erika Miwa Takahama:** Acho que não.  
**Luiz Morais:** É só um aquela aquela criação, aquela geração que a gente dividiu em três etapas aqui do da migração. Aí talvez faça sentido aí avaliar eh tendo uma etapa só já que é criação,  
**Gustavo Akira Uekita:** Mhm.  
**Luiz Morais:** não tem coisa para migrar aí a talvez consiga fazer mais rápido as três juntas, né? Como é criação? Aquela questão de criar o MFI,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** criar o módulo, criar code,  
**Gustavo Akira Uekita:** Hum.  
**Luiz Morais:** a  
**Gustavo Akira Uekita:** Ah, sim. Aí, aí a gente já vai fazer tudo isso por causa que tecnicamente é nosso.  
**Luiz Morais:** gente  
**Gustavo Akira Uekita:** Então tudo vai tudo vai ser cowners nosso, todas as configurações, todas as partes de criação do novo modo, criação de tudo.  
**Luiz Morais:** praticamente não tem para migrar, vai criar coisas novas lá, né?  
**Gustavo Akira Uekita:** Sim, não tem quase nada para não tem nada para migrar,  
**Luiz Morais:** E aí fica mais rápido porque é um PR só,  
**Gustavo Akira Uekita:** né? Você vou  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** ver.  
**Luiz Morais:** Até não para evitar muitas tesques, porque já vai ter as tesques novas das telas do dos componentes novos aí, né?  
**Gustavo Akira Uekita:** Hum. Assim.  
**Luiz Morais:** Só isso.  
**Gustavo Akira Uekita:** Beleza. Valeu, pessoal.  
**Luiz Morais:** Fechou,  
**Erika Miwa Takahama:** Valeu,  
**Gustavo Akira Uekita:** Fechou.  
**Erika Miwa Takahama:** gente. Ciao. Ciao.  
**Luiz Morais:** pessoal.  
**Gustavo Akira Uekita:** Ciao.  
**Luiz Morais:** Não.  
   
 

### A transcrição foi encerrada após 00:28:12

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
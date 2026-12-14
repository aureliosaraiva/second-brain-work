# ð Observações  

 abr. 29, 2026

## \[Contracts\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Core Components Contracts](mailto:core-components-contracts@creditas.com)

Anexos [\[Contracts\] Planning](https://calendar.google.com/calendar/event?eid=a2NuNnJ1aDczcjhhY2IwZGxrZnZybmZiZnFfMjAyNjA0MjlUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?usp=drive_web&tab=t.6j8cpcz492sw) 

  
  

### Resumo

A reunião detalhou a migração para API 3.0 e estruturou épicos para backoffice e contratos assinados.  
  
**Planejamento e Integração API**  
A implementação da versão 3.0 da API ClickSign permitirá a assinatura automática de contratos. Esta funcionalidade é essencial para o fluxo de cartões e novos serviços.  
  
**Definição de Domínios**  
A equipe decidiu que o endpoint de contagem de contratos por CNPJ deve residir no domínio de Banking, e não em Contracts. Esta mudança otimiza a arquitetura de sistemas.  
  
**Estrutura do Backoffice**  
A migração de contratos assinados para a plataforma Documents será consolidada no novo épico de backoffice. Essa decisão centraliza o histórico de documentos conforme o planejado.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Chamar Maicon: Contatar Maicon após finalização do spike para debater sobre entregáveis.
  - \[Guilherme Malinski\] Criar Iniciativa: Criar iniciativa de redesenho do fluxo no Jira. Validar estrutura com Gabi, verificando vinculação ou cálculo IRR.
  - \[Maicon Barbosa Fiuza\] Puxar Monitoria: Iniciar execução da tarefa de monitoria de contratos assinados.
  - \[Guilherme Malinski\] Contatar Ivan: Chamar Ivan para discutir escopo do endpoint de contagem por CNPJ.
  - \[Guilherme Malinski\] Abrir Thread: Abrir thread com Henrique para validar escopo do endpoint CNPJ e determinar time responsável.
  - \[Natan Rodrigues De Oliveira\] Enviar Nome: Enviar o nome da conta existente para Guilherme validar cadastro com Iana da Clicksign.
  - \[Guilherme Malinski\] Validar Conta: Enviar nome da conta para Iana da Clicksign. Verificar cadastro para utilização da assinatura automática.
  - \[Guilherme Malinski\] Separar Épico: Separar épico de migração de contratos para Documents dentro da iniciativa Backoffice.
  - \[Natan Rodrigues De Oliveira\] Criar Épicos: Criar os 2 épicos do redesenho no board. Escrever as descrições usando o Cloud.
  - \[Guilherme Malinski\] Consolidar Iniciativa: Consolidar os 2 épicos criados em uma iniciativa única. Realizar o refino do contexto da iniciativa.

  
  

### Detalhes

  - **Acompanhamento de Tarefas e Endpoints:**:  Guilherme Malinski comunicou que detalhou a tarefa do contrato e a do Henrique, relacionada ao CNPJ, observando que são similares, mas uma envolve a criação de um endpoint e a outra é um dashboard de visualização. Maicon Barbosa Fiuza confirmou que a documentação está completa ([00:00:00](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.qfk2yv2s0n6o)). Guilherme Malinski mencionou que, após a \*spike\*, eles decidirão se haverá duas tarefas entregáveis ou se é possível unificar tudo em um único \*dash\*, e que ele chamará Maicon Barbosa Fiuza para discutir isso ([00:01:03](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.7pou50m0lyek)).
  - **Status da Implementação da Renata e Próximos Passos:**:  Guilherme Malinski relatou que Renata Filippelli tem várias tarefas em andamento e está antecipando algumas, e que eles têm pela frente a criação das telas de assinatura e sucesso. Maicon Barbosa Fiuza questionou se essa criação de telas estaria alinhada com as mudanças discutidas anteriormente, que envolveriam um novo fluxo ([00:03:53](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.lq0qao4jyan7)). Natan Rodrigues De Oliveira esclareceu que há um épico no \*board\* que cobre essas mudanças de tela, que Renata Filippelli puxará após a implementação da API 3.0, iniciando a experiência de assinatura em tela ([00:04:54](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.ws4p6277ls3p)).
  - **Paralelização de Tarefas e Cronograma:**:  Guilherme Malinski buscou confirmar se o redesenho e a criação das telas de assinatura poderiam ocorrer em paralelo sem impacto, e Natan Rodrigues De Oliveira confirmou que sim. Guilherme Malinski então decidiu que o \*backoffice\* viria na sequência para evitar problemas de paralelização, e que certas iniciativas precisam ser concluídas até o final de junho ([00:05:35](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.jaq9f0a3uyu6)). Eles anteciparão tarefas, se necessário, e Guilherme Malinski refinaria a iniciativa do redesenho do fluxo com Gabi para estruturar a iniciativa e os dois épicos sugeridos por Henrique Luiz Sousa ([00:06:28](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.we884g27g29i)).
  - **Contextualização da API 3.0 e Assinatura Automática:**:  Guilherme Malinski detalhou que a implementação da API 3.0 da ClickSign (migração da 1.9 para 3.0) desbloqueia a criação das telas de assinatura e sucesso e a assinatura automática de contratos em nome da Creditas, o que é crucial para a iniciativa de cartões. Esse mecanismo permite que, se um cliente não pagar a fatura do cartão, a dívida seja quitada e um aditivo contratual, assinado pela Creditas, seja gerado ([00:07:28](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.dfuattv3k9lj)). Isso exige a disponibilização de um endpoint de assinatura automática em nome da Creditas, o que só é possível na versão 3.0 da API ([00:08:39](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.ogxe3rpgmtbv)).
  - **Monitoria de Contratos e Endpoint por CNPJ:**:  Guilherme Malinski explicou a necessidade de um dashboard de monitoria de contratos assinados para Maicon Barbosa Fiuza acompanhar o volume de produtos que utilizam \*Contracts\* ([00:08:39](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.ogxe3rpgmtbv)). Ele também detalhou o endpoint de contagem de contratos por CNPJ, necessário para uma iniciativa de consignado para automatizar pagamentos, limitando o número de contratos de um mesmo CNPJ pagos automaticamente por dia. Ele planejou que Maicon Barbosa Fiuza começaria com a \*spike\* de descoberta e depois avaliaria se os dois esforços (monitoria e endpoint) poderiam se tornar um único entregável ([00:09:44](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.1kekod23ctuq)).
  - **Discussão sobre o Domínio do Endpoint de CNPJ:**:  Renato Filippelli questionou se o endpoint de contagem de contratos por CNPJ deveria estar em \*Contracts\*, sugerindo que essa funcionalidade parece mais apropriada para a plataforma de \*Low Application\* ou para ser controlada pela BU específica ([00:15:24](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.yj8yvszfbdyj)). Renato Filippelli e Henrique Luiz Sousa concordaram que a provocação é válida, pois a necessidade (volume de contratos de um CNPJ nos últimos 30 dias) pode ser expansível para outros produtos ([00:16:45](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.4oe5r6de68ts)). Guilherme Malinski reconheceu o ponto levantado, concordando que a funcionalidade parece pertencer ao domínio de \*Banking\*/\*Disbursement\* e não de \*Contracts\*, pois a informação de pagamento e solicitação por CNPJ já está na esteira de \*Banking\* ([00:19:24](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.9k7geo13rufb)). Guilherme Malinski se comprometeu a discutir o ponto com Ivan e Marcelo Onofre do \*Banking\* e abriu uma thread com Henrique Luiz Sousa para estressar o assunto ([00:20:18](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.nrc2zhp9zxt5)).
  - **Esclarecimento sobre a Conta para Assinatura Automática:**:  Natan Rodrigues De Oliveira pediu mais detalhes sobre a assinatura automática, questionando se seria usada uma conta nova ou a existente de \*Loan Restructuring\*. Guilherme Malinski confirmou que a conta existente usada para consignado, auto e Reneg (Fops) seria preferível, pois a criação de uma conta nova exigiria um longo período de cadastro ([00:21:52](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.c1ltreko2xt3)). Natan Rodrigues De Oliveira enviou o nome da conta para Guilherme Malinski confirmar com a Iana da ClickSign se ela está cadastrada para uso com a assinatura automática ([00:23:00](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.hxds8tvg2sej)).
  - **\*\*Iniciativa de Anexar Contratos em \*Documents\*:\*\***:  Natan Rodrigues De Oliveira perguntou se o redesenho incluiria a anexação de documentos na plataforma \*Documents\*. Renato Filippelli explicou que o objetivo é que, ao reformular a plataforma de contratos, os contratos assinados sejam salvos em \*Documents\* para criar um histórico acessível para avaliação futura ([00:24:47](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.gs51ph2v6t4a)). Natan Rodrigues De Oliveira sugeriu alocar essa tarefa em um épico de \*backoffice\*, separada do redesenho, para entregar tudo o que o \*backoffice\* precisa ([00:25:57](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.wh6j3ldfbuho)).
  - **\*\*Plano de Implementação da Arquitetura e \*Backoffice\*:\*\***:  Guilherme Malinski concordou que a migração de contratos para \*Documents\* poderia ser parte do épico de \*backoffice\*, notando que isso está alinhado com outras equipes, como a de seguros, que também precisam salvar documentos ([00:25:57](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.wh6j3ldfbuho)). Guilherme Malinski se comprometeu a criar a iniciativa de reestruturação de contratos no Jira e o épico de migração de contratos para \*Documents\* dentro da iniciativa de \*backoffice\* ([00:27:57](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.ovbro3fd7qm1)). Natan Rodrigues De Oliveira se ofereceu para escrever a descrição dos dois épicos do redesenho, utilizando a tecnologia \*Cloud\* e considerando as métricas de impacto e ganho, com Guilherme Malinski revisando posteriormente ([00:28:58](https://docs.google.com/document/d/1HWcrBo25DQYB7j7pBgHMzfnPKfzkf96xDmXD6goo5kM/edit?ouid=108913238464406425154#heading=h.o9upf04sqcvo)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=WwEBJubJP1fZYXqgBCNnDxIUOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 29 de abr. de 2026

## \[Contracts\] Planning - Transcrição

### 00:00:00

   
**Guilherme Malinski:** E aí, mano? Tá mutado só.  
**Natan Rodrigues De Oliveira:** Alô.  
**Guilherme Malinski:** De boa.  
**Natan Rodrigues De Oliveira:** E aí, Gui?  
**Guilherme Malinski:** Beleza.  
**Natan Rodrigues De Oliveira:** Bom,  
**Guilherme Malinski:** Bom,  
**Erika Miwa Takahama:** E aí, galera,  
**Natan Rodrigues De Oliveira:** e aí,  
**Guilherme Malinski:** e aí, Eric,  
**Natan Rodrigues De Oliveira:** Er  
**Guilherme Malinski:** de boa?  
**Erika Miwa Takahama:** de boa? Vocês  
**Guilherme Malinski:** Bom,  
**Maicon Barbosa Fiuza:** Pronto.  
**Natan Rodrigues De Oliveira:** demais.  
**Guilherme Malinski:** ô Maichael,  
**Erika Miwa Takahama:** passar um café.  
**Guilherme Malinski:** passei lá, passei lá. a tesque do daquele do contrato bem detalhado ali. E aí eu já emendei a do Henrique que ele falou, tá, de CNPJ, que é quase a mesma coisa ali, pelo que eu li ali,  
**Maicon Barbosa Fiuza:** aqui.  
**Guilherme Malinski:** mas uma é a gente fazer um end point pra galera e a outra é um dashboard só para visualizar,  
**Maicon Barbosa Fiuza:** Boa.  
**Guilherme Malinski:** tá?  
**Maicon Barbosa Fiuza:** Eu tava dando uma olhada aqui, ficou bem completinho, mano. Top demais.  
   
 

### 00:01:03

   
**Guilherme Malinski:** Para qualquer coisa você me chama aí, se tiver alguma dúvida eu pedi pro Henrique revisar, principalmente o tópico dois ali, porque eu não sei, eu não entendi muito bem. Eu chamei o Otávio para me explicar, mas a gente tem que abrir esse end point para eles já aprobarem automaticamente um contrato lá, mas no geral acho que não deve ter muito impacto não. Já vou ir ajustando aqui junto enquanto tem que não entra, que daí já ficar mais fácil aqui no para nós. Então aqui vai ter a monitoria de contratos assinados. Criar mais uma end point aí. Só ler aqui de novo. M. Tá, depois da spike, daí depois eu vejo só contigo, ô Maicon, se se vai sair duas tarefas entregáveis ou se dá para fazer tudo de uma vez só no mesmo dash, porque daí depois eu divido aqui. Eu já tentei separar aqui para ver que são duas coisas,  
**Maicon Barbosa Fiuza:** Boa.  
**Guilherme Malinski:** mas daí eu chamo você depois que a gente fizer o spike lá.  
**Maicon Barbosa Fiuza:** Perfeito. linha  
**Guilherme Malinski:** Mas beleza, boa. Tá aí o da Renata, ela tem bastante tarefa ali ainda que ela tá fazendo.  
   
 

### 00:03:53

   
**Maicon Barbosa Fiuza:** certinho.  
**Guilherme Malinski:** Ela falou que ela vai mexendo, ela vai antecipando algumas outras tesques ali. Eu vou deixar essa semana aqui ainda. Se precisar eu estico mais. Aí depois que finalizar a gente tem a criação das telas de assinatura e sucesso que já dá para puxar daí também. E aí vai ter o backofice e o backoffice eu queria casar com o de trust. Deixa eu dar uma olhada aqui como que eu vou puxar o de trust. Daí dá para puxar mais ou menos o mesmo tempo. Terceira semana de maio.  
**Maicon Barbosa Fiuza:** Tem um pontinho ali, mano. Eu acho que confirmar com Natan,  
**Guilherme Malinski:** Segundo  
**Maicon Barbosa Fiuza:** eu acho que esse da criação da tela de assinatura e sucesso, ele vai entrar a partir daquelas mudanças lá que a gente tava vendo ontem, né? Que se acena, entraria naquele novo fluxo, né?  
**Guilherme Malinski:** desse redesenho aqui, né?  
**Maicon Barbosa Fiuza:** Isso.  
**Guilherme Malinski:** Tá.  
**Maicon Barbosa Fiuza:** Acho que a tela também não sei se tô viajando  
**Natan Rodrigues De Oliveira:** Então, então,  
   
 

### 00:04:54

   
**Maicon Barbosa Fiuza:** também.  
**Natan Rodrigues De Oliveira:** eh, tem um tem um épico ali no nosso board que eu acho que já reflete essas mudanças de de telas aí. telos aí que a Renata vai puxar a partir do a partir dessa dessa iniciativa que  
**Maicon Barbosa Fiuza:** А  
**Natan Rodrigues De Oliveira:** ela tá implementando agora, implementar IPI 3.0. Aí a partir disso ela já vai engatilhar com a experiência de assinatura em tela.  
**Guilherme Malinski:** Tá?  
**Natan Rodrigues De Oliveira:** Seria isso,  
**Guilherme Malinski:** Então ela isso aí ela vai criar as telinhas lá do da Clix e a tela de sucesso,  
**Natan Rodrigues De Oliveira:** né?  
**Guilherme Malinski:** certo? E aí no redesenho,  
**Natan Rodrigues De Oliveira:** Eu  
**Guilherme Malinski:** provavelmente a gente vai pegar essas telas que ela criou e vai enquadrar nessa nova arquitetura de conta. É isso,  
**Natan Rodrigues De Oliveira:** ô,  
**Guilherme Malinski:** né?  
**Natan Rodrigues De Oliveira:** eu entendo que sim. Yeah.  
**Guilherme Malinski:** Tá. Então, então acho que dá para fazer em paralelo, talvez, entendeu? Ou não, né? Não sei. Tô pensando aqui.  
**Maicon Barbosa Fiuza:** Sì.  
   
 

### 00:05:35

   
**Guilherme Malinski:** Tem que vir depois ou na ou na tá no telefone? Depois ele responde. Mas eu acho que tem que vir depois então da criação das telas pelo menos, né?  
**Natan Rodrigues De Oliveira:** Oi, gente, vou ter que buscar uma coisa na portaria. Eh, mas rapidinho,  
**Guilherme Malinski:** Vai lá.  
**Natan Rodrigues De Oliveira:** o Gui, você quer responder, você quer perguntar alguma coisa?  
**Guilherme Malinski:** Dá para puxar em paralelo o redesenho e a criatura de telas e assinatura não tem impacto.  
**Natan Rodrigues De Oliveira:** Tá, tá sim.  
**Guilherme Malinski:** Ah, então beleza.  
**Natan Rodrigues De Oliveira:** Não volta já,  
**Guilherme Malinski:** Então show de bola.  
**Natan Rodrigues De Oliveira:** gente.  
**Guilherme Malinski:** Vai lá, vai lá, vai lá. Beleza. Então o backof vem aqui mesmo, porque senão a gente não paraleliza quatro coisas aqui, não. Dependendo esse aqui vai ser um só, mas vai ter três já. Então, puxa depois aqui. Aí vai vir essa parada aqui, né? Essa parada aqui que vim aqui até o fim de junho a gente tem que fazer. Então considerar que a mais uma semaninha  
**Maicon Barbosa Fiuza:** M.  
   
 

### 00:06:28

   
**Guilherme Malinski:** aqui. Deixa eu puxando a W4. Eu já deixo refinado aqui porque a gente precisa fazer. Qualquer coisa a gente antecipa. Beleza. Pronto. É isso. Eu vou só repassar aqui então, tá? que a gente tem mapeado. Eu vou criar essa iniciativa aqui do redesenho do fluxo. Eu só vou ver ela com a Gabi se eu vinculo. Eu acho que não vai vincular em nenhum projeto. Aí eu vou ver com ela como que eu tenho que construir essa iniciativa, se tem que calcular algum IRR, fazer alguma coisa lá para pro time de PPMA para poder ver se prioriza ou não. Mas eu vou criar uma apartada dessa daqui. E aí dessa iniciativa aqui a gente cria dois épicos lá que conforme o Henrique sugeriu também pra gente ter já dois entregáveis separados aqui, tá? Mas eu vou ver lá primeiro qual que é a estrutura de iniciativa que eu tenho que criar para esse tipo de produto, que ele não tá necessariamente incluso em nenhum daqueles projetos, né? Reestruturação, estruturação, não tá em modernização de alta, não tá em nada, só para ficar bem alinhado ali.  
   
 

### 00:07:28

   
**Guilherme Malinski:** Mas só para repassar aqui, então agora a gente tá implementando essa API 3.0 aqui da Click, que é a migração da 1.9 para 3.0. Assim que a gente finaliza ela, a gente consegue desbloquear também para criar as telas de assinatura em tela e a tela de sucesso que a gente tem desenhada lá de acordo com o edit da ClickSign. Já com isso também a gente libera a assinatura automática do contrato, que é uma iniciativa que a gente vai puxar aqui em contracts para cartões. Aí resumindo bem rapidamente como que vai funcionar. Quando o cliente não pagar a fatura do cartão de crédito dele, isso não vai virar uma dívida do cartão de crédito dele. A gente vai quitar essa dívida dele de cartão de crédito que ele não pagou e a gente faz um aditivo no contrato principal de crédito que ele solicitou. E esse contrato aditivo, ele tem que ter uma assinatura. E essa assinatura vai ser em nome da Creditas, conforme todo cliente que for de cartões, vai ter uma cláusula lá no contrato que avisa que a empresa pode assinar um contrato em nome da mesma lá, tá? Então aqui já tá bem alinhado lá com o time de liga ou e jurídico como que vai funcionar.  
   
 

### 00:08:39

   
**Guilherme Malinski:** A gente só vai disponibilizar mais o end point aqui de assinatura automático em nome da Creditas. Aí vão ter que passar uma conta, tem toda uma estrutura lá para possibilitar isso. E isso aqui só dava para fazer na 3.0. Então, a Nala até ficou super feliz lá que a gente já meio que engatilhou isso aqui, porque era uma discussão que demoraria muito tempo para fazer no passado lá. E aí a gente já tá com com isso aqui quase terminando, tá? Então era mais ou menos o mesmo prazo que a Renata tá puxando, era um pouquinho maior ali, mas a gente já tá migrando também. Então é muito legal a gente já ter feito isso antes, que daí já dá pra gente puxar essa iniciativa aqui pro nosso time, tá? Beleza? Aí vai ter essa monitoria de contratos assinados, que é pro MA conseguir monitorar o volume de contratos assinados. Eu deixei bem detalhado isso também de autoecity consignado, que é tudo que passa aqui por contracts hoje. O que não passa por contri controle sobre isso, porque já é uma integração às vezes de às vezes a própria pessoa manualmente ela gera um contrato, uma outra B tem um fluxo de geração interno, então a gente não tem controle, tá?  
   
 

### 00:09:44

   
**Guilherme Malinski:** Então eu deixei detalhado lá que esse é o escopo, mas coloquei também pra gente validar se não tem nenhum outro por dentro ali, tá? Mas eu acho que é só consignado mesmo. Aí eu coloquei também o end point de contagem de contratos por CNPJ, que é paraa iniciativa lá de consignado que eles consignado, na verdade não do banquinho que eles têm, né, pros contratos serem pagos automaticamente ali. E aí o volume esperado é que até 300 contratos passem ali mais ou menos e a gente tem que ter uma volumetria ali pro pessoal poder construir uma automação em cima desses contratos que estão chegando lá no banquinho. Então, por exemplo, se o mesmo CNPJ solicita 30 contratos para serem pagos, aí eu acho que é de consignado, ele vai colocar um limite para que apenas 10 possam ser pagos automático no dia seguinte. O restante espere uma aprovação manual, é para aumentar a fila de aprovação automática para pagamento, tá? Então isso é um end que a gente tem que construir. Eu deixei eles separados assim porque eu tô considerando que o Nat que o Maon primeiro vai olhar para esse spike aqui e depois vai olhar pro outro. Aí depois ele vai me contar lá se dá para separar em dois entregáveis ou se isso aqui vira um só, tá?  
   
 

### 00:10:56

   
**Guilherme Malinski:** Para Mas enfim, só para detalhar aqui que ele não vai puxar os dois ao mesmo tempo, mas que tem dois esforços considerando aqui, tá? Beleza? Aí vai vir esse redesenho do fluxo de geração e assinatura. Eu comentei rapidinho na T, mas é, eu vou criar uma iniciativa ali nova no Gira. Aí eu não sei aonde que eu vou criar, qual que é o board que cria, porque a gente tem o board de core components, mas a maioria das iniciativas lá elas estão vinculadas a algum, como que falei, projeto, algum projeto. E a gente não tá nem um projeto de auto para isso, nem de estruturação e reestruturação. É um projeto nosso de contra isso aqui para melhorar toda a nossa arquitetura, né? Então, só para pra gente depois conseguir criar os dois épicos e vincular a essa iniciativa, tá bom? Aí depois a gente naquele formato que você falou e separar em dois, né? O front e o back lá pra gente já ter os dois entregáveis  
**Henrique Luiz Sousa:** Ô, Gui,  
**Guilherme Malinski:** também.  
**Henrique Luiz Sousa:** eh, essa evolução que a gente vai fazer, ela acaba beneficiando o projeto de alto, né?  
   
 

### 00:11:57

   
**Henrique Luiz Sousa:** Será que não não faria sentido levar para lá também? Ou de repente validar como que a gente faz para entregas cross, né, que vai, na verdade, na verdade ela beneficia todos os clientes ali de contracts, né?  
**Guilherme Malinski:** É, e até até um pouquinho de reestruturação e estruturação em top, que é por conta do template, sabe?  
**Henrique Luiz Sousa:** Sim.  
**Guilherme Malinski:** Então é que eu não sei,  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** por isso que eu preciso ver lá com a Gabi, talvez de como que vai ser esse fluxo. Aí eu apresento mais ou menos a proposta aqui e vejo se eu posso incluir em algum programa. Tem até um programa específico lá pr pra evolução de contracts, mas eu não sei de quem que é, mas tem um específico para isso. De repente pode ser um desse, sabe? Mas eu vou ver certinho e daí eu eu posso alinhar com vocês ali no canal depois,  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** tá?  
**Henrique Luiz Sousa:** Eu lembro que eu migrei pro nosso board o de aquele que era que que o pessoal trabalhou no fim  
**Guilherme Malinski:** Até mais fácil.  
**Henrique Luiz Sousa:** do ano, né, que era a Miriam quem tinha aberto, mas vale alinhar sim se deveria estar nocore componentes mesmo ou não.  
   
 

### 00:12:58

   
**Henrique Luiz Sousa:** Mas pensando que é aquele board é da tribo como um todo, acho que faria sentido. Mesmo que não seja pra entrega principal ali, né, para para alto, mas por ser da tribo a lá também.  
**Guilherme Malinski:** Não, show de bola. Só vou ver se a questão de de ver de vincular num projeto,  
**Henrique Luiz Sousa:** Boa.  
**Guilherme Malinski:** então, mas daí eu alinó lá. Show de bola. Boa. E aí vai vir o backoffice, tá? Que daí o backoffice eu já passei por cima também. A gente vai ter que ter um cantinho nosso de cont lá no novo portal de operações, no novo MDO, para que os analistas de formalização consigam fazer ações manuais do nosso componente de contracts, né? Então, cancelar um contrato já gerado, visualizar o contrato que tá pendente de assinatura, esses estatus também, pendente de assinatura, pago, cancelado, rejeitado, isso vai ter que tá tudo lá naquele cantinho. A gente tá refinando aqui só como que vai ser as visões, tá? o cantinho lá em backoffice para depois eu descer aqui pro time e explicar para vocês e refinar como que vai ser, tá?  
   
 

### 00:14:07

   
**Guilherme Malinski:** Boa. Tem esse ponto aí também. Hoje a gente já não anexa. Ô Natã, uma dúvida. Os contratos que passam aqui por conta que a gente anexa em documents os contratos ou não?  
**Natan Rodrigues De Oliveira:** Não, a gente não anexa.  
**Guilherme Malinski:** Tá. É, isso vai ser um ponto importante pra gente fazer também, mas aí de repente a gente pensa em colocar no redesenho do fluxo aqui essa iniciativa aqui, porque agora todo documento que a gente gera, a gente tem que salvar lá em documents, né? E aí uma dúvida, a gente anexa em documents o contrato assinado e pago ou todo o contrato gerado? Tem um cliente, ele pode ter até, né, mais de 10 contratos gerados e apenas um pago. Eu tenho que anexar todo todo esse histórico lá ou só foi pago? Todos. Tá. Então, beleza,  
**Renato Filippelli:** Eu não sei se vale a pena.  
**Guilherme Malinski:** tranquilo.  
**Renato Filippelli:** Boa tarde, gente. Cheguei atrasado, mas esse do end point contagem de contratos por CNPJ, vale a pena a gente discutir ele ou ainda não tá maduro o suficiente?  
   
 

### 00:15:24

   
**Guilherme Malinski:** Dá para  
**Renato Filippelli:** Isso para mim não parece não parece contra,  
**Guilherme Malinski:** discutir  
**Renato Filippelli:** sabe? É essa essa provocação que ia trazer aqui.  
**Guilherme Malinski:** da contagem de contratos por CNPJ.  
**Renato Filippelli:** Ah,  
**Guilherme Malinski:** Você acha que parece qual  
**Renato Filippelli:** eh,  
**Guilherme Malinski:** time?  
**Renato Filippelli:** hoje a gente tem uma plataforma de de low application, né? Todas as propostas estão ali de alguma forma isso tem que tá  
**Guilherme Malinski:** Aham.  
**Renato Filippelli:** plataformizado e não internamente. É um detalhe que poderia servir para todos os tipos de produtos da Creditas, não só, por exemplo, para consignado. A minha provocação é se isso não deveria estar num componente compartilhado também, essa necessidade de fazer essa avaliação ou no caso se for só de uma BU específica, ela controlar isso, sabe? Só por esse texto e pela explicação para mim num CNPJ, a gente controlar CNP não faz sentido para mim, sabe?  
**Henrique Luiz Sousa:** Essa é uma necessidade que o Otávio trouxe até relacionado com eh com benefícios, né, que eles ele tá automatizando um fluxo que faz, se eu não me engano, é o desembolso automático, aprovação de desembolso, eu não lembro exatamente o fluxo, eu tenho registrado aqui, depois eu compartilho se quiser, mas eles estão automatizando isso.  
   
 

### 00:16:45

   
**Henrique Luiz Sousa:** E para que eles consigam automatizar, eles precisam saber o volume de contratos que um CNPJ teve nos últimos 30 dias. Acho que a provocação é bem válida, assim, a gente avaliar se isso não pode ser expansível para outros produtos e se poderia estar na LANA, né? Acho bem válido, sim, Renato. Só não sei como que a gente exploraria mais esse tema aí, olhando para pra Low em si.  
**Renato Filippelli:** É, para mim não tá fazendo sentido tá no assim best contract, sabe? No componente de contract. De alguma forma, low application sabe se foi aprovado ou desembolsado e se precisar fazer alguma contagem, eles já tem essa informação, só não sabem aferir de fato, sabe? Vamos pensar assim, os steps a gente tem low application do produto benefícios e se foi de fato feito o desembolso, um exemplo. A partir daí eh pode-se chegar nessa nessa necessidade de de fazer um count de um período referente a um CNPJ específico, no meu ponto de vista. Mas de novo, a gente já tá começando a entrar no detalhe, né? Talvez eh quando for começar a falar desse tema, a gente entender um pouco mais e para ver se faz sentido a minha provocação.  
   
 

### 00:18:14

   
**Guilherme Malinski:** É, o Maon tá com ele na mão já tá para puxar ali no geral ele. que tá meio que esse de monitoria de contratos assinados, ele tá vinculado com esse daqui na mesma spike para descoberta, tá? Então o monitoria de contrato eh é uma necessidade que o Maçalo trouxeram para que a gente comece a criar uma rastreabilidade aqui em Contrax do volume dos produtos que utilizam contracts a gente construir uma rastreabilidade desse volume, tá? Então hoje lá na Click a gente tem mais de 1 milhão de contratos gerados ali, tipo pro mês, acho alguma coisa assim. muita coisa de várias contas diferentes,  
**Renato Filippelli:** Então aí beleza, de contagem tudo bem,  
**Guilherme Malinski:** muitos.  
**Renato Filippelli:** a gente consegue fazer um grupo, né?  
**Guilherme Malinski:** Isso aí a gente separa por produto lá e aí vai ter autoecut consignado, que são os dois que a gente hoje tem controle, que é o que passam em cont. E aí em cima desse mesmo spike que a gente passou tem o tópico dois, que é esse doend point de contagem por CNPJ também. Eu entendi sua provocação, porque isso é lá no banquinho, não é em cont mesmo, né?  
**Renato Filippelli:** Eh,  
   
 

### 00:19:24

   
**Guilherme Malinski:** E já tem tudo isso.  
**Renato Filippelli:** eu queria estressar um pouco mais esse  
**Guilherme Malinski:** Eh, e esse daí eu acho que já tem tudo isso que você falou mesmo lá, porque quando entra na fila do banquinho, ele já tem essa, tem tudo, volume de contratos que tão passando, qual que é o CNPJ que tá solicitando um pagamento, se foi pago ou não, lá na esteira do banquinho, né? Aqui em CRX a gente só manda a solicitação para desembolso pro banquinho, né? Eu entendi agora a sua provocação. Se é se é sobre domínio do contrato e não do desembolso, tudo bem ser aqui, mas como é do contrato que tá solicitando um pagamento por CNPJ nos últimos 30 dias, se já constrói no banquinho uma função que qualquer produto que passar lá vai ter, né? Agora eu entendi o que você quis dizer,  
**Renato Filippelli:** É, a responsabilidade para mim tá tá sendo quebrada aí,  
**Guilherme Malinski:** tá?  
**Renato Filippelli:** né?  
**Guilherme Malinski:** É, eu acho. É, eu também acho,  
**Renato Filippelli:** No.  
**Guilherme Malinski:** porque aqui é banquinho, né? Aqui cai na fila de desembolso lá.  
   
 

### 00:20:18

   
**Guilherme Malinski:** Tá bom. Eu vou, eu acho que eu, quem que tá cuidando hoje lá da esteira de banking com a Miriam? Alguém sabe? O El ou o Stef lá? Eu não lembro se o Manu ainda tá.  
**Natan Rodrigues De Oliveira:** O o Ivan e o Onofre. O Ivan é o El e o Onofre é o o  
**Guilherme Malinski:** A bo  
**Natan Rodrigues De Oliveira:** Stef.  
**Guilherme Malinski:** tá o Onofre, Marcelo Onofre, né?  
**Natan Rodrigues De Oliveira:** Isso.  
**Guilherme Malinski:** Tá, eu vou chamar o Ivan aqui e aí eu já já aí, ô ô, Maon, você pode puxar essa da monitoria mesmo, tá? Dos contratos. E aí, essa segunda aí acho que eu vou vou ver hoje ainda,  
**Maicon Barbosa Fiuza:** Não.  
**Guilherme Malinski:** tá? Já vou chamar o Ivan aqui e eu vou fazer uma provocação lá.  
**Maicon Barbosa Fiuza:** Beleza.  
**Guilherme Malinski:** Eu abro uma trad Henrique aqui também, só pra gente poder estressar um pouco, tá? E para ver se não faz sentido, tá? Lá que aí daí já serve até para qualquer outra iniciativa de outro produto, para qualquer outra coisa, tá bom?  
   
 

### 00:21:11

   
**Natan Rodrigues De Oliveira:** menos home equity, né, que não passa pela scd de aqui da Creditas,  
**Guilherme Malinski:** Quem?  
**Natan Rodrigues De Oliveira:** menos home equity,  
**Guilherme Malinski:** Ah,  
**Natan Rodrigues De Oliveira:** que não passa pela scd.  
**Guilherme Malinski:** é  
**Natan Rodrigues De Oliveira:** Aí se for uma coisa mais geral,  
**Guilherme Malinski:** sim.  
**Natan Rodrigues De Oliveira:** talvez eh deixar aqui mesmo em plataformas, mas não em contratos.  
**Guilherme Malinski:** Não, perfeito. Isso daí é realmente e e nem se home é engraçado, né? Como que vai fazer com home, né? Tô pensando aqui que é outra outro esquema, mas é problema para depois. Mas tá bom. Vou abrir uma trad aqui e aí eu já refino esse ponto aqui, tá? O CNPJ. Foi boa provocação aí, ô Renato, também concordo com você aí. Beleza. Bom, galera, é isso, tá? tem mapeada por enquanto.  
**Natan Rodrigues De Oliveira:** Ô,  
**Guilherme Malinski:** A gente fala  
**Natan Rodrigues De Oliveira:** ô, Gui, eu só tenho uma pergunta sobre assentura do contrato. Eu tava fora ali, né? Fui pegar meu almoço e eu usei aqui o Catch Me Up,  
   
 

### 00:21:52

   
**Guilherme Malinski:** aí,  
**Natan Rodrigues De Oliveira:** mas não ficou tão legal. Você pode só passar ali, por favor, pela por essa assinatura automática. Eu queria entender se a gente vai ter que usar uma outra conta diferente ou se a gente pode continuar usando a nossa conta de lowan  
**Guilherme Malinski:** Boa. Isso é, isso é legal você ter perguntado,  
**Natan Rodrigues De Oliveira:** restructory.  
**Guilherme Malinski:** tá? Essa conta é uma conta já existente que a gente já tem lá com aquele que sai, né, para gerar os contratos. E aí uma outra dúvida, ela mesmo a gente usa para consignado, alto tudo é isso,  
**Natan Rodrigues De Oliveira:** E pra Reneg também, que é Fops.  
**Guilherme Malinski:** tá? Pode ser ela mesma, tá? Aí eu só acho que vale quando a gente esver puxando essa. Eu peguei a documentação, eu peguei também o e-mail de dúvida técnica que eles me mandaram, só alinhar certinho. Ou melhor ainda, me manda o nome dessa conta certinho que eu vou mandar direto pra Iana da Clicks lá que ela faz essa esse essa ponte com a gente, o time dele de tech para ver se essa conta já tá cadastrada lá pra gente poder usar essa assinatura automática.  
   
 

### 00:23:00

   
**Guilherme Malinski:** E tipo,  
**Natan Rodrigues De Oliveira:** Так.  
**Guilherme Malinski:** se tem algum problema, qual que é o parâmetro, eu já vou começar a dar uma conversada com ela para ver se tem algum impacto, tá? Mas no geral é usar uma conta nova, uma conta existente, nossa, já conta nova não, tá bom? Porque pelo que eu vi,  
**Natan Rodrigues De Oliveira:** Tá,  
**Guilherme Malinski:** ela falou que ia ter que ter um período de cadastro lá de uma conta nova e aí não ia dar certo. Então tem que ser uma existente mesmo.  
**Natan Rodrigues De Oliveira:** tá, mandei ali no seu privado, tá,  
**Guilherme Malinski:** Beleza?  
**Natan Rodrigues De Oliveira:** cara?  
**Guilherme Malinski:** Depois eu  
**Natan Rodrigues De Oliveira:** pelo pelo pelo fluxo aí de assinatura automática que existe ali na documentação  
**Guilherme Malinski:** mostrar.  
**Natan Rodrigues De Oliveira:** da Clix Sign, parece ser uma coisa bem simples, a gente só precisa mesmo cadastrar acreditas, aí al algum representante de acreditas vai confirmar e a gente pode usar, né? Parece ser algo simples, tá?  
**Guilherme Malinski:** Não,  
**Natan Rodrigues De Oliveira:** E ainda se a gente não precisar criar uma conta nova,  
**Guilherme Malinski:** perfeito.  
**Natan Rodrigues De Oliveira:** puder reutilizar a nossa conta de low restructuring, p\*\*\*\*, aí mais fácil  
   
 

### 00:23:54

   
**Guilherme Malinski:** Show de bola. Pra gente é melhor ainda,  
**Natan Rodrigues De Oliveira:** ainda.  
**Guilherme Malinski:** tá? Eu só vou confirmar com ela se essa contra já tem cadastrada lá. Não sei. Só vou confirmar, né? Vai saber se precisa fazer alguma coisa.  
**Natan Rodrigues De Oliveira:** Sim, sim.  
**Guilherme Malinski:** E aí a data máxima desse é até fim de junho também. Se der algum BO, algum xabu, a gente tem mais um prazo aí também, tá? E aí conforme eu coloquei ela lá na frente, mas se a gente for liberando outra tarefa, a gente pode puxar ela antes, tá? Eu vou começar a trazer as tarefas que estão planejadas para mais para frente trazer ela já paraa gente já ficar pronto para ir puxando conforme for liberando, pra gente começar a fazer a engrenagem do time girar aqui, tá? Para conseguir pensar em coisa mais paraa frente também, de meses mais para frente, enfim, que agora eu tô puxando, refinando e já passando, né? Então tá meio corrido aqui para até para pro time aqui no geral, né? Então, só paraa gente ficar alinhado que daqui um tempo vai ficar mais de boa aqui o nosso planejamento, tá?  
   
 

### 00:24:47

   
**Guilherme Malinski:** Belê.  
**Natan Rodrigues De Oliveira:** E só uma última pergunta sobre o redesenho ali. Eh, o Renato trouxe essa questão de anexar os documentos. Isso, isso vai entrar nessa mesma iniciativa? A gente separa as iniciativas para quando a gente precisa entregar esse esse anexar contrato na plataforma de documents?  
**Guilherme Malinski:** Cara,  
**Renato Filippelli:** Cara, eh,  
**Guilherme Malinski:** ó, aí  
**Renato Filippelli:** deixa eu só complementar para quando essa pergunta é bem abstrata, né? Mas assim, a gente precisa reformular a plataforma de contratos. A ideia é que quando isso acontecer o documentos, a gente tenha os contratos assinados,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** ficar mais essa abordagem, sabe? Porque assim, vamos pensar qualquer dado do cliente,  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** ele vai conseguir ver ou a pessoa que for acessar algum BFCOF, você vai conseguir ver todos os as informações que o cliente fez na Acreditas. E contrato é uma delas, né? Assinatura de um contrato. Ele passou por algum momento, é um histórico que pode ser muito válido para alguma  
**Natan Rodrigues De Oliveira:** Entendi.  
**Renato Filippelli:** avaliação agêntica mais para frente, sabe?  
   
 

### 00:25:57

   
**Natan Rodrigues De Oliveira:** Boa. Ô, Gui, o que eu ia sugerir, então, em vez da gente colocar como uma feature a ser entregue desse épico de redesenho, a gente colocar num épico de backoffice, porque como é uma coisa um pouco apartada ali do que que eu vou fazer dentro desse redesenho, talvez colocar ali como como pendência de backoffice, aí a gente já entrega tudo que backoffice precisa.  
**Guilherme Malinski:** Pode ser. Não, para mim não, não tem problema também, tá? E aí, tipo,  
**Natan Rodrigues De Oliveira:** Beleza?  
**Guilherme Malinski:** só para contextualizar nesse tema,  
**Natan Rodrigues De Oliveira:** M.  
**Guilherme Malinski:** o time de seguros também vai precisar fazer isso. Eles estão começando agora, tá? Então eles têm todos esses documentos para começar a salvar em documents, né? Então são muitas coisas também. que também tem um pouco de dependência em Trust, que é Trust que cuida de documents hoje, de criar os grupos e os types lá para vincular cada documento, né? Então, para seguros, a gente tá começando a discutir isso um pouco lá sobre alguns types que a gente hoje não tem, né? Então, sei lá, chata, a gente não salva nada de communication lá, né?  
   
 

### 00:26:52

   
**Guilherme Malinski:** Relatório de comunicação nem nada. Mas enfim, então no geral eu acho que é mais só para chovendo molhado que o Renato falou, a gente não tem muito um prazo, mas conforme a gente for evoluindo aqui a arquitetura, a gente tem que fazer essa migração para já se adequar à estrutura dos outros produtos aqui também, né? E aí depois eu mostro o backoffice lá, tá? Acho que vocês ficaram curiosos aí também de como que vai ser, mas no geral é mais isso que o Renato falou, dá para ver uma visão geral de todos os produtos que aquele cliente tem, se ele tem seguro contratado já, se ele já tem um consignado, que já tá pago. E no futuro isso virá uma solução bem bem única, né? Eh, você tem um produto creditas e não consignado, sabe? Se o cara já solicitou um consignado, eu preciso de novo pedir uma biometria, por exemplo, sabe? Se eu confirmei que é aquele cara mesmo? Então é uma das coisas que a que o pessoal a galera tá falando Ccique, né, pra galera que manja mais que a tropa CCI aí tá querendo, né? Então da gente ter uma visão de um produto que ele pode ser reaproveitado as informações e a esteira para outro produto também facilitar uma contratação, tá?  
   
 

### 00:27:57

   
**Guilherme Malinski:** Entendeu? Então eu vou criar hoje ainda a iniciativa lá, eu vou falar com a Gabi daqui a pouco para poder criar essa iniciativa de reestruturação de contrato. E essa de backoffice aqui eu já vou separar então o Éepico pra gente fazer a migração dos contratos para documents. Isso não precisa criar nada em trusth, se eu não me engano. Já tem lá o group de contracts e o type já tem vinculado. Depois eu pego a tabelinha que o Akira me mandou que já tem lá também um repositório. E aí eu mando tudo aqui na nesse eco que eu vou criar e aí já fica mais fácil aqui também pra gente puxar mais para frente, tá? Mas beleza. Aí Natan, depois eu só te chamo para você me dar uma força no na descrição do redesenho para ver se eu não esqueci nada, tá? Eu vou pegar sua apresentação que você fez, eu vou tentar mandar o Tô tô testando para caramba esse cloud aqui, mano. Ele tá começando a me agradar bastante das transcrição que ele tá pegando, tá? Tô gostando bastante. Eu vou pedir para ele tentar dar uma olhada no que você passou, pegar o documento que você montou, vou mandar ele dar uma olhada e tentar montar em em uma descrição que mostra o impacto e o ganho que a gente vai ter.  
   
 

### 00:28:58

   
**Guilherme Malinski:** E aí depois você só dá uma refinada para ver se faltou alguma  
**Natan Rodrigues De Oliveira:** Beleza. Eh,  
**Guilherme Malinski:** coisa.  
**Natan Rodrigues De Oliveira:** eu só só ia te perguntar, só ia propor um outro ponto. É, e cria ali o os épicos para mim, ô Gui, porque aí eu eu posso fazer essa escrita também via cloud, porque eu tenho algumas outras considerações para colocar ali no nesse prompt, tá? Aí eh se a gente puder inverter,  
**Guilherme Malinski:** Tá.  
**Natan Rodrigues De Oliveira:** então eu escrevo aí depois você revisa depois e adiciona o que você precisa adicionar com entregáveis ali, né? Valor de entrega. Acho que foi isso que você comentou. Pode ser assim?  
**Guilherme Malinski:** Tá. Vamos. Então você quer abrir os dois épicos lá então? Que daí dos épicos eu crio a iniciativa.  
**Natan Rodrigues De Oliveira:** Mash,  
**Guilherme Malinski:** Não precisa vincular agora,  
**Natan Rodrigues De Oliveira:** não, beleza.  
**Guilherme Malinski:** não tem problema não é não.  
**Natan Rodrigues De Oliveira:** Achei que que era dependência. Beleza, eu crio  
**Guilherme Malinski:** Você pode criar o épico do dos dois épicos que você criar,  
   
 

### 00:29:45

   
**Natan Rodrigues De Oliveira:** então.  
**Guilherme Malinski:** eu faço uma iniciativa contendo o contexto dos dois entregáveis, que vai ser os dois épics, né?  
**Natan Rodrigues De Oliveira:** Fechado. É isso.  
**Guilherme Malinski:** Aí eu vejo lá e aí eu tento consolidar numa iniciativa e a gente só refine,  
**Natan Rodrigues De Oliveira:** Fechou. Fechou. Yeah.  
**Guilherme Malinski:** tá bom? Mas pode criar naquele board nosso mesmo, depois eu vinculo. Pode deixar sem vincular em nada. Tá bom? Fechou? Belê, galera. Mais algum ponto, alguma dúvida? Bom, fechou. Então, e já falei também, eu tô montando uma visão estratégica aqui até fim do ano e aí depois eu apresento para vocês, tá? A Gabi remarcou a agenda, não consegui apresentar, vai ser paraa semana que vem. Assim que eu apresentar ela aprovar, eu trago para vocês aqui. Beleza? Valeu, galera.  
**Natan Rodrigues De Oliveira:** Valeu, gente.  
**Henrique Luiz Sousa:** Valeu,  
**Natan Rodrigues De Oliveira:** Bom trabalho.  
**Erika Miwa Takahama:** Valeu,  
**Maicon Barbosa Fiuza:** Aleluia,  
**Erika Miwa Takahama:** pessoal.  
**Maicon Barbosa Fiuza:** gente.  
**Erika Miwa Takahama:** Tchau, tchau.  
**Apresentação de Guilherme Malinski:** M.  
   
 

### A transcrição foi encerrada após 00:30:42

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
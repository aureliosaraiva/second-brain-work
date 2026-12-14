# **ð Observações**  

 nov. 4, 2026

## **\[Discovery\] Operação de chargeback (Orchestration \<\> Credit Card)**

convidado [Lucas Souza](mailto:lucas.souza2@creditas.com) [Amanda Rieth Torbes](mailto:amanda.torbes@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Mateus Alcova](mailto:mateus.alcova@creditas.com.br) [Naionara Ramos De Maceda](mailto:naionara.maceda@creditas.com) [Kauan Takeda](mailto:kauan.takeda@creditas.com.br) [Camila Venancio](mailto:camila.venancio@creditas.com)

Anexos [\[Discovery\] Operação de chargeback (Orchestration \<\> Credit Card)](https://calendar.google.com/calendar/event?eid=MHRmZ2Jvb2lmbXBwbWpkMDd0ZWQybG9iaHYgbHVjYXMuc291emEyQGNyZWRpdGFzLmNvbQ)

Registros da reunião [Transcrição](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?usp=drive_web&tab=t.wikzbgfem5ig) [Gravação](https://drive.google.com/file/d/1O6prbs0nHakbpP51SCAVqsKvSfcHLo_d/view?usp=drive_web) 

  
  

### **Resumo**

Retomada do rollout via discussão sobre chargeback e Zorro Desk e Temporal IO  
  
**Retomada do Rollout**  
Implementação de estrutura de chargeback é pré-requisito para retomar o rollout do cartão de crédito.  
  
**Uso do Zorro Desk**  
Contestação de compras deve ser tratada como ticket de suporte via Zorro Desk.  
  
**Fluxo e Prazos**  
Experiência no aplicativo será mantida e tickets concentrados no Zorro Desk para filtragem.

  
  

### **Decisões**

## **Alinhada**

  - **Simplificação arquitetural sem uso de orquestrador** O grupo concordou em adotar uma abordagem arquitetural simples para a primeira versão, dispensando o uso de um orquestrador complexo.
  - **Manutenção da experiência de contestação no aplicativo** Ficou estabelecido que a interface de contestação continuará disponível na experiência do aplicativo do cliente.
  - **Adoção do ZorroDesk para gestão de contestações** A primeira versão do fluxo de chargeback utilizará exclusivamente o ZorroDesk, desconsiderando a criação de um módulo dedicado no backoffice.

  
  

### **Próximas etapas**

  - \[Lucas Souza\] Investigar uso do Zorro: Investigar se o time de fraude utiliza o Zorro Desk para operações de atendimento.
  - \[Lucas Souza\] Consultar Zandoná: Consultar Zandoná para obter detalhes sobre a utilização, boas práticas e orientações técnicas do Zorro.
  - \[Lucas Souza\] Alinhar com Fraude: Alinhar com o time de fraude a nova estrutura de atendimento para contestações de charge back via Zorro.
  - \[Lucas Souza\] Discutir App: Conversar com João sobre o desenvolvimento de uma aba de visualização e fluxo de contestações dentro do aplicativo.

  
  

### **Detalhes**

**Retomada do Rollout de Cartão de Crédito e Necessidade de Estrutura de Chargeback**: Lucas Souza explicou que, para retomar o rollout do cartão de crédito e aumentar o volume do produto, é um pré-requisito a implementação de uma estrutura de operação de charge back com a participação do time de fraude. Atualmente, a contestação no aplicativo não passa por análise manual de fraude. Lucas Souza propôs inicialmente usar o tarefador de "decisões assistidas", mas constatou que o recurso está vinculado à originação (LAAP) e não pode ser reutilizado, sendo necessário criar um módulo separado baseado no identificador da transação.

-----

**Uso do Zorro Desk para Gestão de Contestações**: Aurelio Saraiva argumentou que o sistema de "decisões assistidas" foi feito exclusivamente para originação e formalização, recomendando que a contestação de compras seja tratada como um ticket de suporte via Zorro Desk, complementado por um módulo de backoffice para operações de estorno com logs e auditoria ([00:02:33](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.x5l3nnrc49kh)). Lucas Souza e Marcelo Rodrigues (Marcelinho) levantaram dúvidas sobre o uso do Zorro pelo time de fraude, e Aurelio Saraiva sugeriu conversar com Zandoná para esclarecer os detalhes de uso da ferramenta ([00:03:49](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.tojs4qc05h7u)).

-----

**Fluxo Operacional de Contestação e Integração com a Pomelo**: Lucas Souza detalhou o fluxo pretendido: a pessoa contesta no aplicativo, o cartão é bloqueado, abre-se um ticket simultâneo para triagem exclusiva do time de fraude e, se considerado válido, a informação é enviada à Pomelo (terceira responsável pelos cartões) para validação externa ([00:05:50](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.vmtl653hbp2a)). Igor F A Rodrigues confirmou que já existe uma ponte de integração conectada com a Pomelo baseada em webhooks e status de disputa ([00:13:38](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.pfdfixhzgb40)).

-----

**Avaliação do Orquestrador Temporal IO**: Marcelo Rodrigues (Marcelinho) levantou a questão da orquestração do fluxo de longo prazo, sugerindo o uso da ferramenta Temporal IO contratada pela empresa, já que o orquestrador atual é restrito ao aplicativo ([00:09:04](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.5g39muvjtzdk)). Aurelio Saraiva ponderou que, para um fluxo determinístico básico com regras fixas que não devem mudar nos próximos seis meses a um ano, construir um backend simples sem o Temporal é o mais adequado para evitar complexidade desnecessária, com o que Lucas Souza concordou para manter a primeira versão simples ([00:10:02](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.jvpd8h5jbjmm)).

-----

**Gestão de Prazos e Regras de Negócio para Disputas**: Igor F A Rodrigues questionou sobre a gestão dos prazos da bandeira e rastreamento de riscos ([00:14:46](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.h8dxdkkk7srj)). Lucas Souza esclareceu que as regras de prazo, como o limite de 90 dias para o cliente contestar a compra, ficarão do lado interno antes de abrir o ticket no Zorro, enquanto o prazo de 30 dias para dar uma resposta e reunir evidências será controlado internamente e acompanhado a partir da abertura do ticket ([00:15:45](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.8el56fgbdnvc)).

-----

**Definição da Primeira Versão do Processo de Chargeback**: Lucas Souza concluiu o direcionamento para a primeira versão, determinando que a experiência no aplicativo será mantida, os tickets serão concentrados no Zorro Desk sob um tipo específico de "charge back" para filtragem da fila, a criação do módulo no backoffice será desconsiderada inicialmente, e o time fará um alinhamento prévio com o time de fraude para validar a operação ([00:12:12](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.kaq6w92z73w6)) ([00:14:46](https://docs.google.com/document/d/13aj7tL9vWmAyHTxNEA3-jkQi_oO0qeeiAxkMly_c8fI/edit?ouid=108913238464406425154#heading=h.h8dxdkkk7srj)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ptFObYz16ZuaZxo1KgIPDxIUOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=pt-BR) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 nov. 4, 2026

## **\[Discovery\] Operação de chargeback (Orchestration \<\> Credit Card) - Transcrição**

### **00:00:00**

  

**Lucas Souza:** que eu vou até colocar para gravar, fica, às vezes a anotação ela inventa coisa, né, gente? Seguinte, eh, se mais pessoas conseguirem participar, eles vão entrando na sequência. Mas o que que qual que é a o cenário aqui que a gente tá querendo conversar? O pra gente retomar o rollout do cartão de crédito, voltar a aumentar, dar volume realmente pro produto, um dos pré-requisitos que a gente definiu internamente junto com um time de fraude e time é time de fraude basicamente é a implementação eh estrutura de operação de charge back. Hoje a gente já tem uma jornadinha ali dentro do aplicativo que permite a contestação da compra, mas ela ela não passa por uma análise manual do time de fraude. Nosso time de fraude ainda não não participa dessa operação e a gente precisa que eles participem. Para isso, a nossa ideia inicial foi, cara, se preciso executar uma tarefa, vamos colocar no tarefador desses sonhos assistidas que já existe, que parece ser o caminho natural. Aí eu abri aquela trad que a gente conversou ontem e pelo a explicação que Marcelinho trouxe é dentro do backofice, beleza?

  
  

### **00:01:17**

  

**Lucas Souza:** Faz sentido estar ali dentro desse contexto, mas a gente precisa criar um módulo separado, não dá para usar o decisões assistidas, eh, até porque o fluxo da Lap já encerrou, não tem que nascer nada vinculado à LAAP. E o o que vai realmente ser o nosso a nossa variável, nossa fixa, né, identificação fixa do do de quem tá criando essa tarefa é o identificador da transação. Então a pessoa vai entrar em contato ali pelo aplicativo, falar: "Eu quero que essa transação seja contestada e esse vai ser o nosso ponto de referência para gerar uma nova tarefa". E e aí eu queria usar essa agenda aqui pra gente entender assim em linhas gerais o qual o caminho que a gente deve seguir de implementação, o que que que a gente tem que fazer exatamente é para dar realmente um banho de loja pra galera aqui da Squad de de cartão de crédito pra gente saber por onde que a gente começa, aprendizados que a gente teve com decisões assistidas pra gente não escorregar na mesma casca de banana. ali, eh, e, e aí a gente estruturar realmente uma solução para implementar esse cara.

  
  

### **00:02:33**

  

**Lucas Souza:** Hum. Aí, a partir disso a gente conversa. Manda aí, Aurelia.

**Aurelio Saraiva:** Bom, eh, é que assim, a decisões assistida, ela foi foi feita exclusivamente para camada de originação, tá? Então, assim, ela não é reaproveitável, né, para outra coisa que não seja originação em si, né? Eh, até porque a gente tá falando de eh a decisão assistida nada mais é do que uma eh uma tarefa de formalização, tá? Então, esse tá esse basicamente é o conceito ali, tá? Então ele tá totalmente amarrado a uma láp. contestação de uma compra para mim nada mais é do que um ticket de suporte e via Zorro Zorro Desk, ou seja, né, cada contestação, né, de uma compra, né, deveria ser um ticket da Zorrodesk, né, claro, eu posso ter uma tarefa de back para realizar realmente a operação, né, eh, de contestação, de fazer o o o restorno, sei lá, o que for, o que tem que fazer, né, no backofice, né, mas para mim, no final do dia é uma fila de gestão do do de Zorrodesc no dia a dia, tá?

  
  

### **00:03:49**

  

**Aurelio Saraiva:** Eh, então assim, nesse ponto, eh, eu não preciso nem pensar em tarefadores, coisas do gêno, sabe? Porque o próprio Zorrodesc já tem esse todo esse esse controle aí de de estorno, tá? Aí sim, o que que eu preciso fazer agora para poder fazer o estorno, né? Ou seja, alguém tem que lá e apertar o botão e estornar esse valor. Isso é uma operação de backoffice já, né? Isso sim poderia ser uma um módulo dentro do backoffice, né? Onde sabe a não sei, né? Quem que for fazer a a operação de estorno, né? Ela vai acessar lá, digita o CPF, digita o número da, sei lá, o número da da transação, né? E sei lá, estornar ali, né? Aí tem todo o log, auditoria e tudo mais, né? Mas assim, eu eu me parece que dá para simplificar bastante aqui esse esse processo, né?

**Lucas Souza:** Uhum. Você sabe dizer se o time de fraude hoje de usa os ovo?

**Aurelio Saraiva:** Não sei.

**Lucas Souza:** Tá. Eu aí eu fico de investigar esse cara, eu descubro.

  
  

### **00:04:50**

  

**Aurelio Saraiva:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Eu acho que não.

**Lucas Souza:** Mas aqui eu também acho que não.

**Marcelo Rodrigues (Marcelinho):** Acho que mais comercial.

**Lucas Souza:** Acho que seria um É, mas aí eu fa gente começa

**Aurelio Saraiva:** É assim,

**Lucas Souza:** criar.

**Aurelio Saraiva:** eu eu recomendaria trocar uma ideia com Zandoná, tá? Que ele ele tá bem ligado ali com a parte de Zorro, explicar a situação ali assim e trocar uma ideia com ele, tá? Eu acho que ele tem bastante detalhes para eh te orientar ali até quem tá usando, quem não tá usando, forma de utilização, tá?

**Lucas Souza:** Uhum.

**Aurelio Saraiva:** Mas assim, para mim uma contestação naé que para mim é um é um ticket de suporte que alguém abriu externamente pra gente, né?

**Lucas Souza:** Uhum. É que aí a gente a gente tem não é exclusivamente o nosso time que vai atuar, né? Porque só para explicar rapidinho o fluxo, não sei se vocês chegaram a dar uma olhada no que eu tinha mandado, a pessoa ela contesta no aplicativo e aí dependendo do motivo da contestação, a gente já tem que bloquear o cartão dele.

  
  

### **00:05:50**

  

**Lucas Souza:** Então já tem que acontecer esse esse fluxo de bloqueio. Mas aí coisa antes de abrir o ticket, na verdade simultâneo a abertura de um ticket que vai chegar, aí tem essa triagem interna do time de fraude que a gente tá entendendo aonde que vai acontecer, se vai ser no Zorro, se vai ser no Deco independente da onde acontecer, tem que acontecer a triagem exclusiva do time de fraude, ainda não não existe time de operações para fazer essa triagem. Eh, depois disso, se o time de FL considera como válido, aí tem que abrir um, tem que enviar essa informação para Pomelo, que é o o terceiro responsável pelo pelo pelos cartões de crédito, para eles fazerem uma análise deles do lado de lá. Então, passa por uma pré-triagem nossa para ir cair para uma triagem da Pomelo para verificar se a solicitação ela vale. E aí a pomelo, isso volta pra gente com pra gente retornar pro cliente ou vai direto pro Aí aqui não importa se vai para lá, mas vai voltar uma resposta pra gente de tipo: "Ah, Pomelo decidiu que é válido, não é válido ou precisa de novas informações." Então isso aqui vai continuar acontecendo.

  
  

### **00:07:02**

  

**Lucas Souza:** E parece que o a ideia do ticket ela faz sentido se a gente conseguir manter ele aberto com essas essas esses acionáveis que a gente vai ter de comunicação com a Pomelo, porque se uma vez que a pessoa tomou uma decisão dentro do ticket, o ticket fecha e aí a gente não consegue mais interagir com ele, eu acho que aí é é ruim, a gente perde esse tracking do que tá acontecendo. Então, preciso que o que tá acontecendo no atendimento ali, isso seja é vivo, né? Então, vai continuar rolando até a gente considerar fechar realmente essa essa requisição. Não dá pra gente fechar o ticket ou se fechar esse tem que ser reaberto. Aí eu não sei como funciona no Zorro, se ele uma vez que encerrou já era, se isso vai ficar em standby, vai ficar contando FLA pra galera.

**Aurelio Saraiva:** É, não sei.

**Lucas Souza:** Eu não conheço nada de lá.

**Aurelio Saraiva:** Tirei que tirei que o o Zik talvez tenha esses detalhes,

**Lucas Souza:** Угу.

**Aurelio Saraiva:** tá?

**Marcelo Rodrigues (Marcelinho):** Mas eu imagino que não tem workflow complexo lá, né, Aurélio?

  
  

### **00:08:06**

  

**Marcelo Rodrigues (Marcelinho):** Acho que é mais atendimento só, né? Surprise, tipo essa coisa.

**Aurelio Saraiva:** Isso não é assim, ele tem um atendimento surprise, né? Todo workflow aí, por exemplo, integração com pomelo, bandeira, tudo mais, isso aí é, isso aí é regra interna nossa, tá?

**Marcelo Rodrigues (Marcelinho):** Isso.

**Aurelio Saraiva:** O ticket nada mais é do que o registro da,

**Lucas Souza:** Угуm.

**Aurelio Saraiva:** da, da interação com o cliente, né? E toda comunicação com o cliente, ele tá rolando através de de ticket, né? Né? Eh, ali fica tudo registrado, né? Talvez ligação telefônica, uma mensagem de chat que alguém tá chamando, sei lá, qualquer coisa do gênero aí seria tudo por ali, tá? Mas toda a parte operacional e de disputa, acessar pommelo, coisas assim, bloquear cartão,

**Marcelo Rodrigues (Marcelinho):** M.

**Lucas Souza:** Uhum.

**Aurelio Saraiva:** estornar, tudo isso aí é é interno nosso.

**Lucas Souza:** Nossa.

**Aurelio Saraiva:** Isso é isso é nosso workflow, tá?

**Lucas Souza:** Beleza. Tá. Eu vou ter que entender um pouquinho de zoorro agora, então eu vou ter que chamar os andar para entender de zorro.

  
  

### **00:09:04**

  

**Marcelo Rodrigues (Marcelinho):** Isso é aí são dois pontos que que vão ter aqui, né? Essa parte do Z acho que já atende essa parte do, né? a gente acredita que atende já essa parte aí da triagem e tal e do contato. E a gente tem um segundo problema que é orquestração. Aí é o ponto que a gente tava falando, né, que não cabe. O orchestrator hoje ele é ele precisa dar no application, então não faz sentido, ele atende outra necessidade. Mas existe a ferramenta que é o Tempor IO que a gente tem contratado aqui, que pode ser usado em algum outro projeto. Aí eu não sei, Aurélio, você tem alguma coisa mais de plataforma ou se fica aí de forma independente para tratar no pós-originação, porque esse aqui é um caso, por exemplo, que acho que alguma API de back end conseguiria usar o tempo para orquestrar esse long run aí, né?

**Aurelio Saraiva:** É, é teria que eh É, quem quiser usar o tempor pode usar ele diretamente, né? Não precisa passar pelo orchestra, né?

  
  

### **00:10:02**

  

**Marcelo Rodrigues (Marcelinho):** Isso, exato. Mas não tem nenhum backend cross, né, que faça, por exemplo,

**Aurelio Saraiva:** Não,

**Marcelo Rodrigues (Marcelinho):** esse serviço, né? Então, teria que ser um backend de vocês mesmo, assim novo, né?

**Lucas Souza:** Угу.

**Aurelio Saraiva:** sim. Teria que construir ali ali em si, né? Mas assim, eh, mas também avaliaria aí o quanto que eu preciso do temporal aqui, tá? assim, às vezes vale a pena começar simples e não e não complicar com uma arquitetura mais complexa de orquestrador, quando na verdade o fluxo aqui ele não vai mudar nos próximos seis um ano, sabe?

**Marcelo Rodrigues (Marcelinho):** É,

**Aurelio Saraiva:** Sabe,

**Marcelo Rodrigues (Marcelinho):** tem isso também.

**Aurelio Saraiva:** eh, eh, a gente fala de colocar o orquestrador, tá? Quando a gente tem eh fluxo que eh que tá constante constantemente mudando, sendo evoluído, trocar ordem, trocar parâmetros, né? Eh, aqui me parece que é um fluxo normal de if else no código às vezes que

**Lucas Souza:** Fix. Mhm.

**Aurelio Saraiva:** que é é regra regra determinística é muito básica, né?

**Marcelo Rodrigues (Marcelinho):** Isso é que ele ajuda também a em algumas outras coisas, por exemplo, retentativas, ah, espera mais tempo, são fluxos mais complexos, realmente.

  
  

### **00:11:08**

  

**Aurelio Saraiva:** Угу.

**Marcelo Rodrigues (Marcelinho):** Se realmente não tiver isso também não vejo sentido. Mas o tempo para ajuda além. Não, eu não diria que é só que a única premissa é você ter um fluxo que muda constantemente. A gente pode ter um fluxo mais fixo, mas só que ele é mais complexo, né? Você determina, espere um ano para entrar em contato de novo, tipo isso, sabe?

**Lucas Souza:** Vem.

**Marcelo Rodrigues (Marcelinho):** Aí como é que você vai fazer para manter essa mensagem durante um ano? Então o tempo eu resolveria para você.

**Aurelio Saraiva:** Угуm.

**Lucas Souza:** É aqui a ideia é realmente conversar simples. Então quanto quanto mais desculpa a gente conseguir enxugar agora para entregar, eu preciso que o time de FL consiga fazer uma triagem para começar. É isso. Eu precisa validar, olhar para aquilo e falar isso segue ou não segue? para comer, sabe? Eu preciso que isso aconteça. E aí o restante das regras a gente joga aqui pro nosso lado mesmo. Quando comunica pomelo, quando envia, recebe coisa, aí a gente traz pro pro lado de cá e se precisar a gente evoluir depois.

  
  

### **00:12:12**

  

**Aurelio Saraiva:** M.

**Lucas Souza:** Aí eu vou ter que entender só essa parte do Zorro. Então aí eu não sei se Camila e Igor tiveram algum contato com o Zorro para não

**Igor F A Rodrigues:** Não.

**Lucas Souza:** que aí o o que chegar aqui do naquele fluxo de contestação vai ter que virar o ticket dentro do Zorro. Aí lá no Zorro já deve ter a estrutura de fila lá paraa turma atender e a partir do que eles responderem lá, definirem no Zorro, a gente vai escutar isso e decidir se manda ou não para Pomelo.

**Camila Venancio:** Eh, só vendo se eu entendi, então, a gente mantém a experiência no app. Acho que foi isso que você acabou de falar, Lucas, mas só eh recapitulando,

**Lucas Souza:** Uhum.

**Camila Venancio:** a gente vai manter a experiência no app. Aí essa experiência no app, quando o usuário clicar, que vai abrir esse ticket no Zorro aqui internamente, tá bom?

**Lucas Souza:** É isso.

**Camila Venancio:** Yeah.

**Lucas Souza:** Uhum. A ideia é manter a experiência isso. E aí a gente ir evoluindo aquele aquele filtro de pré-triagem que a gente tem, que hoje tá simples, mas a gente pode expandir um pouco mais.

  
  

### **00:13:38**

  

**Lucas Souza:** Mas a ideia a partir dessa triagem que a gente faz dentro do app, coleta as informações das respostas e cria o ticket no Zorro. Tá aí a comunicação com a pomel já tem, né, Igor? Já existe alguma coisa de integração de conversa para pomel?

**Igor F A Rodrigues:** Sim. Eh, que que existe, né? a gente recebe a questão dos abhooks, a gente também já já tem a questão dos status ali já mapeados sobre disputa. Ã, é isso. E a gente tem essa essa ponte já conectada com a Palmela. Então o que que estaria em tese ali é essa parte, né,

**Lucas Souza:** Mhm.

**Igor F A Rodrigues:** dessa integração ali para reunir as evidências e entrar em contato ali se vai ou não para comelo,

**Lucas Souza:** Eu

**Igor F A Rodrigues:** né? Eh, por exemplo, não sei, é, uma dúvida também é se vai ter uma tela operacional, né? Faz sentido ter uma tela agora para poder ter essa visibilidade desses charbacks

**Lucas Souza:** acho que seria dentro do próprio Zorro.

  
  

### **00:14:46**

  

**Igor F A Rodrigues:** dentro do próprio Z.

**Lucas Souza:** Dentro do próprio Zorro deve ter a Vamos ter que criar o ticket do tipo charge back. E aí a galera conseguir filtrar essa fila de charge back específica lá no Zovo.

**Igor F A Rodrigues:** Tá? Então a gente concentra tudo no Zorro, tá? Beleza.

**Lucas Souza:** É.

**Igor F A Rodrigues:** Eh, ah, ah, tem uma outra coisa sobre gestão de prazo, tipo, como que a genteia essa questão, né, dos prazos de bandeira, de poder rastrear, né? É essa questão, né?

**Lucas Souza:** Mas para qual você tá comentando?

**Igor F A Rodrigues:** É porque você tem a disputa, né?

**Lucas Souza:** Uhum.

**Igor F A Rodrigues:** E aí você tem um risco da da do prazo ali. Aí você tem que fazer uma locação para para caso, né, para debitar ali. Aí você pode ter esse risco de perda, você pode ter essa eh uma inspiração automática que toda disputa tem, né?

**Lucas Souza:** Uhum.

**Igor F A Rodrigues:** Eu não sei se foi levantado esse ponto também,

  
  

### **00:15:45**

  

**Lucas Souza:** Eu acho que essas regras ficam todas do nosso lado aí.

**Igor F A Rodrigues:** tá?

**Lucas Souza:** Eh, aí vai ter primeiro regra de prazo de abertura. fica aqui na decisão nossa antes de abrir o ticket na Zorro.

**Igor F A Rodrigues:** Tá.

**Lucas Souza:** Aí, ah, estourou o prazo de, acho que é 90 dias que ele tem para poder contestar aquela compra. Já nem abri o ticket, fala: "Ó, essa compra passou do prazo, você não pode contestar mais". Aí ele abriu isso. Aí vai ter um prazo, vou chutar um número aqui de 30 dias pra gente dar um retorno. Aí isso aqui vai ser controlado dentro do Zorro. dentro do jogo,

**Igor F A Rodrigues:** Tak.

**Lucas Souza:** não. Na verdade, a gente tem que ter a regra do nosso lado para acompanhar desde a abertura do ticket. Ó, o ticket foi aberto em 4/11 de 2026. 30 dias a gente tem que eh reunir as

**Igor F A Rodrigues:** reunir as evidências e mandar para a

**Lucas Souza:** evidências e responder esse cara. E aí a gente precisa de um alguma forma sinalizar pro time de Cláudia, ó, esse ticket tá em aberto.

  
  

### **00:16:41**

  

**Lucas Souza:** Eu não sei se o Zorro faz isso, mas a gente avisar, ó, esse ticket precisa de resposta até tal dia.

**Igor F A Rodrigues:** tá.

**Lucas Souza:** Até tal dia.

**Igor F A Rodrigues:** Então, para, só para entender, então, se a pessoa ou o operador abrir uma disputa, a gente primeiro tem que fazer essa triagem para aí sim a gente entrar em contato com o pomelo para enviar essas

**Lucas Souza:** Uhum.

**Igor F A Rodrigues:** evidências. Aí sim. Ah, beleza.

**Lucas Souza:** É isso.

**Igor F A Rodrigues:** Que aí vai ter um aí por isso que entra a parte da gestão lá que tava da de risco,

**Lucas Souza:** Uhum.

**Igor F A Rodrigues:** que aí você tem que fazer o tracking, você tem que ter um deadline. Então você é 90 dias,

**Lucas Souza:** Eu acho que são 90 dias mesmo.

**Igor F A Rodrigues:** não. Ah, tá tranquilo. Então tem,

**Lucas Souza:** Não,

**Igor F A Rodrigues:** tá,

**Lucas Souza:** não lembro de cabeça, mas acho que é isso meso.

**Igor F A Rodrigues:** tá.

  
  

### **00:17:18**

  

**Lucas Souza:** Aí uma vez que a gente confirmou, o pessoal respondeu ali dentro do prazo, aí a gente tem que mandar para Pomelo e acompanhar o prazo de resposta da Pomelo. Tem um tempo de prazo de resposta da Pomelo também na documentação. Tem que olhar lá depois, mas tem esse prazo pra gente acompanhar e ir cobrando a Pomelo. Se eles não, eles devem responder rápido, mas se eles não responderem pra gente ir cobrando também. Aí uma vez que eles retornam, aí vai ter esse fluxo de coleta de evidência, provavelmente para essa resposta de tipo, preciso de mais print, preciso de comprovante de compra, preciso de não sei o quê. Eh, a gente tem que desenhar isso aqui, pensar em como que vai ser, se o Zorro permite a gente manter o mesmo ticket aberto ou reabrir o mesmo ticket para que a exiba a informação dentro do do aplicativo da pessoa ou se a gente tem que pensar no fluxo alternativo aqui. Eu não sei, não conheço de para falar.

**Igor F A Rodrigues:** Tá dúvida. Eh, hoje a gente não tem isso na tela, né?

  
  

### **00:18:21**

  

**Igor F A Rodrigues:** Tipo, ó, cliente vai lá, visualiza,

**Lucas Souza:** Não,

**Igor F A Rodrigues:** não, né?

**Lucas Souza:** hoje não.

**Igor F A Rodrigues:** Tá,

**Lucas Souza:** Hoje só tem aquela triagem e um abraço.

**Igor F A Rodrigues:** tá. Que aí teria que ter uma um fluxo lá de eh contestação do na parte do app, né?

**Lucas Souza:** É, vamos ter que ter um essa aba nossa. Inclusive, é bom falar com o João sobre isso,

**Igor F A Rodrigues:** Uhum. Tem que aí a eu tô pensando no fluxo ali da de cartão, mas depois a gente pode discutir isso, senão alonga demais.

**Lucas Souza:** não. Tranquilo. Aí acho que para essa parte aqui, eu não sei se o time de fraudient em contato direto com com o cliente, a gente vai ter que talvez envolver uma pessoa consultora aqui, um fluxo com consultores para para solicitar a evidência.

**Igor F A Rodrigues:** Так.

**Lucas Souza:** Mas aí é a gente a gente desenha quando desenhar certinho a gente a gente envolve quem tem que envolver.

**Igor F A Rodrigues:** Bom,

  
  

### **00:19:16**

  

**Lucas Souza:** Mas beleza, acho que fez sentido aqui. Aí só preciso confirmar então se o time de fraude usa o Zorro. Se eles usarem o Zorro melhor dos mundos. É só a gente criar um tipo de ticket diferente e aí acho só bem asas vai ter que ter essa integração com a Zoro para poder criar o ticket, mas acho que fez sentido. Beleza. Bom, gente, maravilha. Vamos desconsiderar então nessa primeira versão o a criação dentro do backoff.

**Igor F A Rodrigues:** Так.

**Lucas Souza:** Vamos manter lá dentro do do Zorro. Acho que vale um alinhamento com o time de fraude para combinar esse jogo. Se eles considerarem que precisa ter alguma coisa no Bost, a gente volta a conversar. Mas a princípio acho que não, não precisa, não fez sentido para mim a explicação. Beleza.

**Igor F A Rodrigues:** Ó,

**Lucas Souza:** Eh, agora vamos paraeta e trabalhar.

**Igor F A Rodrigues:** boa.

**Lucas Souza:** Aurélio Marcelinho, obrigado, viu, pelas explicações.

**Igor F A Rodrigues:** Valeu demais.

**Lucas Souza:** Eh,

**Aurelio Saraiva:** Valeu, gente.

**Lucas Souza:** valeu. Acho que aí agora a gente trabalhar aqui.

**Igor F A Rodrigues:** Tá bom. Valeu, gente.

**Marcelo Rodrigues (Marcelinho):** Bom dia,

**Lucas Souza:** Valeu,

**Igor F A Rodrigues:** Bom dia.

**Camila Venancio:** Valeu. Tchau.

  
  

### **A transcrição foi encerrada após 00:20:25**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
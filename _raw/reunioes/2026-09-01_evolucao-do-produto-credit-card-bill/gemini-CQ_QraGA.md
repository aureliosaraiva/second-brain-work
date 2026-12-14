# **ð Observações**  

 set. 1, 2026

## **Evolução do produto Credit Card Bill**

convidado [Renato Filippelli](mailto:renato.filippelli@creditas.com) [Filipe Zonatto Gusson](mailto:filipe.gusson@creditas.com) [Igor F A Rodrigues](mailto:igor.rodrigues@creditas.com) [André Nery](mailto:andre.nery@creditas.com) [Marcelo Rodrigues (Marcelinho)](mailto:marcelo.rodrigues@creditas.com.br) [Amanda Ogoshi](mailto:amanda.ogoshi@creditas.com) [Camila Venancio](mailto:camila.venancio@creditas.com) [Eduardo Dias](mailto:eduardo.dias@creditas.com) [Eduardo Costa](mailto:jose.costa@creditas.com) [Creditcard Team](mailto:creditcard-team@creditas.com) [~~Ana Lucia~~](mailto:ana.lucia@creditas.com) [~~Aurelio Saraiva~~](mailto:aurelio.saraiva@creditas.com.br)

Anexos [Evolução do produto Credit Card Bill](https://calendar.google.com/calendar/event?eid=N2VybmZqZmQ3ZXEybWdlcHMwaTI0M3MzajcgbWFyY2Vsby5yb2RyaWd1ZXNAY3JlZGl0YXMuY29tLmJy)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?usp=drive_web&tab=t.ocqm7yrjixir) 

  
  

### **Resumo**

A reunião alinhou estratégias para a padronização do fluxo de cartões e a otimização da Loan Application.  
  
**Desafios na arquitetura atual**  
Dificuldades no fluxo atual de cartões impedem a integração simples da Loan Application. A natureza da operação exige distinção contábil entre produtos e refinanciamentos.  
  
**Viabilidade da geração tardia**  
A possibilidade técnica de adiar a criação da Loan Application para o momento da inadimplência foi validada. O sistema poderá acessar precificação sem identificadores prévios.  
  
**Padronização do fluxo centralizado**  
A decisão de centralizar as Loan Applications no orquestrador estabelece cartões como um subtipo de crédito automotivo. A padronização elimina a dependência de processos fragmentados.

  
  

### **Decisões**

## **Precisa de mais conversa**

  - **Viabilidade da mudança do Pricing ID** A equipe iniciou a avaliação da viabilidade técnica para ajustar a criação da LAP utilizando o Pricing ID, exigindo validação com o time de pricing e análise de esforço.

  

## **Alinhada**

  - **Estratégia de centralização e LAP** A equipe definiu a estratégia de migrar a criação da aplicação de empréstimo (LAP) para o momento da inadimplência e centralizar as operações de cartão de crédito no orquestrador padronizado.

  
  

### **Próximas etapas**

  - \[André Nery\] Validar esforço técnico: Validar o esforço técnico necessário para alterar o fluxo de criação da Loan Application no cartão de crédito, garantindo que o pricing ID seja persistido corretamente antes da criação da aplicação.
  - \[André Nery\] Consultar time de pricing: Consultar o time de pricing para confirmar a viabilidade de buscar o pricing por meio do ID retornado pela simulação, em vez de depender exclusivamente do ID da Loan Application.
  - \[Filipe Zonatto Gusson\] Estudar identificação de origem: Estudar e propor a melhor forma de identificar a origem da operação nas Loan Applications (como a criação de um novo operation type ou atributo) para distinguir operações de cartão de crédito de outros fluxos.
  - \[Filipe Zonatto Gusson\] Compartilhar estudo: Enviar o estudo sobre a reestruturação do fluxo de crédito para o time de cartões. Solicitar a validação e a estimativa de esforço necessária para a implementação.
  - \[Marcelo Rodrigues (Marcelinho)\] Resumir alinhamento: Publicar um resumo da reunião com os pontos alinhados e os próximos passos na PRD.

  
  

### **Detalhes**

  - **Fluxo de cartões e uso da Loan Application (LAP)**: Marcelo Rodrigues (Marcelinho) esclarece que a "Loan Application" (LAP) é utilizada atualmente no fluxo de cartões devido à obrigatoriedade da BSP, pois não existe um fluxo de pedido automático que não passe pelo cliente ([00:09:05](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.7xdqr6hqncx)). Eduardo Costa destaca a confusão conceitual entre "novo empréstimo" e "alteração de contrato", explicando que o "top-up aditivo" de cartão de crédito não entrega dinheiro ao cliente, mas utiliza o valor para quitar a fatura ([00:10:10](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.m0zw55s142ew)).
  - **Desafios na classificação do produto**: André Nery e Eduardo Costa discutem a dificuldade em diferenciar produtos dentro da LAP ao lidar com "Credit Card Bill" e refinanciamentos, especialmente prevendo futuros fluxos para Home Equity ([00:11:29](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.5rp75nwcax4u)). Filipe Zonatto Gusson aponta que a contabilidade exige que o pagamento da fatura via Pix seja tratado como um "IQ" (Interno), e não como um desembolso tradicional, o que adiciona complexidade à natureza da operação ([00:14:43](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.w3q3qekxr14m)).
  - **Separação entre Servicing e Originação**: Marcelo Rodrigues (Marcelinho) observa que, embora o ciclo de cobrança devesse estar no domínio de "servicing", a complexidade do fluxo de cartões impede uma integração simples imediata ([00:15:57](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.vvvuu1qx3u61)). Eduardo Costa propõe que a LAP só deveria ser gerada no momento em que houver a intenção de criar um contrato, e não durante a espera pelo pagamento da fatura, levantando dúvidas sobre a estratégia atual de criação antecipada ([00:18:09](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.bm87vbvqqk1z)).
  - **Motivação para criação antecipada da LAP**: Filipe Zonatto Gusson explica que, atualmente, o time de cartões cria a LAP no fechamento da fatura para rodar processos de "pricing" e "decisioning", mantendo as condições ativas durante o ciclo de vida do cartão ([00:19:21](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.rz5gcb6wtml0)). André Nery sugere que a necessidade de criar a LAP tão cedo pode ser mitigada caso o sistema passe a buscar o "Pricing ID" em um endpoint específico, eliminando a dependência do "Lap ID" como único identificador ([00:22:10](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.rgx2tneymmsr)).
  - **Visão estratégica de longo prazo e times**: Marcelo Rodrigues (Marcelinho) e Eduardo Costa discutem a necessidade de evoluir para uma arquitetura onde times de produto não operem em silos, permitindo que o fluxo de "servicing" seja tratado de forma padronizada ([00:24:44](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.y79x0dsqy3xf)). Felipe Zonatto Gusson menciona que o time de reestruturação atual poderá absorver o gerenciamento de top-ups de cartão, reduzindo a dependência de times específicos de cartão no futuro ([00:25:48](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.ifoghqfi6kxx)).
  - **Conceito de produto de limites**: André Nery introduz a pauta sobre a evolução para um produto de "limites" (um balde único para Auto e Home), com o qual Marcelo Rodrigues (Marcelinho) concorda, destacando que essa abordagem permitiria unificar os fluxos e resolver a questão de onde armazenar os limites do cliente ([00:28:37](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.zeoaua6wmu9q)).
  - **Viabilidade técnica da geração tardia da LAP**: O grupo valida a possibilidade técnica de adiar a criação da LAP para o momento da inadimplência. André Nery e Filipe Zonatto Gusson confirmam que é viável alterar o sistema para buscar informações de pricing sem a necessidade de uma LAP prévia, desde que os contratos sejam adaptados ([00:30:38](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.z05ogaore98s)).
  - **Flexibilidade e regras de negócio para o cliente**: Renato Filippelli questiona se o cliente teria autonomia para solicitar valores adicionais ou renegociar durante o período de vencimento da fatura ([00:34:06](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.4l5ex8nk0249)). Marcelo Rodrigues (Marcelinho) e André Nery argumentam que o fluxo de cartão é focado, e solicitações adicionais seriam tratadas como operações separadas (renegociação), mantendo o sistema simples e evitando comportamentos indesejados de usuários ([00:36:18](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.a3dwh3mkwbkl)).
  - **Complexidade no tipo de produto**: Marcelo Rodrigues (Marcelinho) aponta problemas ao usar o campo "Product Type" na LAP para diferenciar Auto de Home, sugerindo que o orquestrador padronizado deveria usar o "Operation Type" como seletor para evitar checagens adicionais complexas ([00:39:28](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.hy878w2o40ic)) ([00:45:02](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.tla90k69kzdx)).
  - **Proposta de padronização do fluxo**: O grupo concorda com a ideia de centralizar as LAPs de cartões no orquestrador, onde o cartão passaria a ser tratado como um "Auto Equity" com um "Operation Type" específico de cartão, permitindo que o fluxo seja padronizado e independente do produto original ([00:42:41](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.y75qix8qdtj7)).
  - **Próximos passos e validação**: Filipe Zonatto Gusson ressalta a importância de envolver o time de cartões para avaliar o esforço de refatoração, especialmente devido ao uso da entidade "Ledger Record" ([00:46:55](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.abu1zd1nqei7)). Eduardo Costa solicita que Marcelo Rodrigues (Marcelinho) documente os alinhamentos na "Trada", reforçando que, embora a priorização ainda precise ser definida, o caminho para o novo padrão está claro ([00:50:41](https://docs.google.com/document/d/1PV4WDfC77WYVrhSZJcS71Ymu2q6IDEqGSGxCQ_QraGA/edit?ouid=108913238464406425154#heading=h.21z7iax54vld)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=gQd9WJcCiSPjKcGU_u53DxIWOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.****  
***

# **ð Transcrição***  
*

 set. 1, 2026

## **Evolução do produto Credit Card Bill - Transcrição**

### **00:01:12**

  

**Renato Filippelli:** He. Que cheiro\! Que que abre? Fecha aqui, mãe. He.

**Marcelo Rodrigues (Marcelinho):** Olá.

**Renato Filippelli:** Ei,

**Marcelo Rodrigues (Marcelinho):** Tô apanhando lá com o end toend, cara. Tá quebrando stag aí. Tô mandando e consertando aqui.

**Renato Filippelli:** tá quebrando o Ah,

**Marcelo Rodrigues (Marcelinho):** Web.

**Renato Filippelli:** hum. Não é o que o Mat fez no GitHub.

**Marcelo Rodrigues (Marcelinho):** Aquele que o mat face

**Renato Filippelli:** Ah.

**Marcelo Rodrigues (Marcelinho):** no.

**Renato Filippelli:** Ele tinha quebrado já tava quebrado faz um tempo já.

**Marcelo Rodrigues (Marcelinho):** Então tô dando uma atualizada aqui porque eu eu preciso testar um uma Ixe, acho que vai estragar aqui o depois o resumo, né? Ver se dá para dar stop.

**Renato Filippelli:** Eu já dei um berro, mãe.

  
  

### **A sessão foi encerrada após 00:04:31**

  

### **00:08:52**

  

**Eduardo Costa:** O Igor voltou rápido de férias, só que uma semana

**André Nery:** Так.

**Igor F A Rodrigues:** Uma semaninha,

**Eduardo Costa:** só.

**Igor F A Rodrigues:** né?

**Eduardo Costa:** Já vai começar a ter jogo infinito agora,

**Marcelo Rodrigues (Marcelinho):** Aí

**Eduardo Costa:** né?

  
  

### **00:09:05**

  

**Eduardo Costa:** Setembro e outubro vai lançar o monte.

**Marcelo Rodrigues (Marcelinho):** sim. Boa. Então, eh, a gente tava conversando lá da da do fluxo, né, de cartões, né? Eu acho que a Ana Lucia explicou muito bem ali na trad e aí consegui entender melhor, depois fui olhando, relendo, relendo, aí deu para entender o que vocês quiseram dizer ali, né? Eh, hoje, na verdade, só tem esse fluxo de cartão ali passando por dentro da L application porque é uma obrigatoriedade da BSP, porque não tem, não existe fluxo de um pedido automático, tipo um pedido espontâneo ali da BU sem passar pelo cliente. Então, por isso que a trala numa LAN application, né? E aí, acho que por isso que foi criado esse ponto. Aí eu fiquei na dúvida só olhando, acho que a curto prazo, tá beleza, acho que é aquilo mesmo, vamos fazer aquela iniciativa ali que vocês falaram, tá perfeito, vamos embora. Aí aqui era mais pra gente já pelo menos gerar um brainstorm, porque eu acho que também vai ser importante a participação do Aurélio ali para ele ter uma noção depois, né? Mas é bom a gente pelo menos mastigar um pouquinho aqui também o que que a gente entende, né, em cada fluxo.

  
  

### **00:10:10**

  

**Marcelo Rodrigues (Marcelinho):** Hoje na a Lua Application foi pensada como um pedido de tipo uma uma solicitação mesmo, né? Um um não exatamente um um pedido de empréstimo, mas deixa eu lembrar aqui qual o termo que foi usado. Deixa eu pegar aqui a deixa eu compartilhar a tela. Acho que é mais fácil, né?

**Eduardo Costa:** São três conceitos, né, de novo empréstimo, eh, novo empréstimo e alterações de um contrato, né? E e aí quando a gente fala de alteração em contrato, isso vale desde alterar um contrato que já existe, alguma condição dele, ou você finalizar um contrato e gerar um novo. Aí eu acho que o que gera confusão é que quando a gente fala de fluxo de cartão de crédito e parcela, quando o cliente não paga a parcela, a gente tá gerando eh é um conceito de empréstimo,

**Marcelo Rodrigues (Marcelinho):** M.

**Eduardo Costa:** a gente tá gerando um top, é como se fosse um aditivo. É que a gente tá acostumado a pensar que top é um fluxo que o dinheiro vai pro cliente na mão dele. E realmente até hoje era assim. Nesse caso vai ser um top aditivo porque eu vou gerar um contrato novo de auto equity, só que o dinheiro não vai pra mão do cliente, a gente vai usar esse dinheiro para pagar a fatura deles, né?

  
  

### **00:11:29**

  

**Eduardo Costa:** Eu eu confesso que eu demorei para entender isso também. Quando o pessoal falava top aditivo cartão, eu falei:"Não, pô, mas isso não é top, mas agora eu acho que faz sentido." Eh, aí pelo que entendi,

**Marcelo Rodrigues (Marcelinho):** Так.

**Eduardo Costa:** até esse ponto, né? Que a gente sempre cria o application. Se o cliente paga, a gente poderia só finalizar ela. Se o cliente não pagar, a gente vai avançar alguns steps e gerar um contrato novo. É isso, né?

**Marcelo Rodrigues (Marcelinho):** Isso é é que eu acho que o ponto ali é que a gente tá falando de duas low applications, né? Eh, esse ponto ali do top, eu concordo, isso na verdade tem que ser criado, só que tem uma outra L application nesse meio do caminho que é o Credit Car Bill, né? Aí, esse é o ponto que eu fiquei preocupado, que distou um pouquinho do que a gente falou sobre esse conceito. Aí me corrige aí, André, como que funciona esse CR carbill. Entendi que André, né, Igor, né, eh, eu entendi que quando tem lá o a chega próximo do pagamento, é criado um Credit Card Bill, certo?

  
  

### **00:12:33**

  

**André Nery:** Na verdade, toda fatura a gente gera um credit card bill quando a gente gera uma fatura,

**Marcelo Rodrigues (Marcelinho):** Alapa,

**André Nery:** porque aí a gente já persiste as informações da Lap e também a gente pega lá a precificação, né, de pring e tudo mais. E aí essa lápid de credit card bill a gente transforma em empréstimo caso o cliente não pague.

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** valeu.

**Renato Filippelli:** foi que documentou aqui,

**Marcelo Rodrigues (Marcelinho):** Perfeito. Então,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** só que são duas.

**André Nery:** Uhum.

**Marcelo Rodrigues (Marcelinho):** A application. Se o cliente não pagar, então tem a cred. E se ele não pagar, aí sim abre uma outra application de

**Eduardo Costa:** Então esse é o problema.

**Marcelo Rodrigues (Marcelinho):** top.

**Eduardo Costa:** hoje vai usar a mesma low application. E eu acho que isso inclusive é um dos pontos de discussão, é que quando de fato gera um contrato,

**Marcelo Rodrigues (Marcelinho):** Hum.

**Eduardo Costa:** gera o CB filhote e tudo mais, a gente gerou uma low application com product, né?

**Marcelo Rodrigues (Marcelinho):** Entendi.

**Eduardo Costa:** Sendo que quando chegar lá em Loa não existe esse termo, esse produto, né?

  
  

### **00:13:27**

  

**Eduardo Costa:** é um produto de alto autorefinanciamento, até porque amanhã a gente vai ter esse mesmo fluxo para home. Então eu vou começar a ter low applications que de clientes que não pagaram fatura de alta e home, né? E se a gente só olhar para essa L application com esse tipo de credit card Bill, a gente não vai conseguir diferenciar o produto que tá atrelado inicialmente.

**Renato Filippelli:** Ah, isso é em que em que interno não seria tratado como um

**Marcelo Rodrigues (Marcelinho):** Então,

**Renato Filippelli:** débito,

**Marcelo Rodrigues (Marcelinho):** mas é aquele problema um pouco maior do que eu imaginava, então,

**Renato Filippelli:** não.

**Marcelo Rodrigues (Marcelinho):** porque a

**Renato Filippelli:** Ele é uma reestruturação.

**Filipe Zonatto Gusson:** Sim, mas é um é um é um interno. É um IQ interno, mas assim, o pagamento é tratado como interno, né? Mas não existe um contrato a ser quitado, né? Eh, eh, a que tá, porque assim, o que o Edu falou ali, até o o pessoal de cartão pode explicar até melhor, tecnicamente o cliente já tá com um dinheiro, né, que é o dinheiro que ele gastou do cartão, da fatura. Ã, o que a gente tá pagando aqui é um caixa negativo da fintec que pagou esse dinheiro pro cliente, né?

  
  

### **00:14:43**

  

**Filipe Zonatto Gusson:** Então ele é tratado como um porque por questão de contabilidade, né? A contabilidade pediu que isso fosse tratado como um ICE e não um desembolso, por exemplo, né? Mas poderia ter sido tratado como um desembolso, né? Até faria talvez mais sentido ser tratado como um desembolso para um beneficiário CNPJ, né? 50 para alto fim do que como IQ propriamente dito, né? Mas eh contabilidade pediu que fosse tratado, então, realmente como um IQ para aparecer lá nos relatórios deles, né? Eh, só que de novo não existe, ele não está quitando um contrato, ele não tá pagando um contrato, né? Ele tá pagando uma pendência que ficou na fintec, né? E até um IQ meio estranho, né? Porque é o único IQ aqui na na SC dentro da SCD que é feito via Pix, né?

**Marcelo Rodrigues (Marcelinho):** Exato. é que aí entra o ponto, né, da do que a gente tava falando aqui, dessa parte do ciclo de vida, né, que acontece, a gente tem a separação aqui, beleza, que existe uma entrada de leads, mas é outra coisa, mas aqui, ó, eh, fluxo normal de contratação.

  
  

### **00:15:57**

  

**Marcelo Rodrigues (Marcelinho):** Então, hoje a gente tem essa ideia do fluxo de contratação, uma contratação de um produto. A LAP atua justamente aqui em cima, então ela começa e termina aqui quando faz um boarding lá pra LANOA. Depois que foi feito um board para lô, aí a LAP já morreu, ela não atua mais. E aí aqui dentro de ah dessa parte aqui que a gente aqui embaixo, né, que a gente chama de service é que é feito essa parte do ciclo de cobrança. Mas eu entendi a complexidade, acho que não dá para ser tão simples assim como a gente resolve a parada, mas pelo desenho inicial era toda geração de boleto, lembrete ou cobrança, negativação, seria feito em servicing, um domínio de servicing. Eu acho que esse ponto do cartão de crédito também se encaixaria aqui, mas eu entendo que eh a gente tem uma outra complexidade aí que é como eu teria que refatorar todo o fluxo para conseguir enquadrar como se fosse um eh porque a gente só tem o conceito de top em cima de uma operação, né? A gente não tem sobre outra. E aqui que entra o ponto de dúvida, né? Como que ficou?

  
  

### **00:17:04**

  

**Marcelo Rodrigues (Marcelinho):** Pode ir falar.

**Renato Filippelli:** Cara, eu acho que é uma reestruturação essa operação que a gente tá falando. Pode ser um IQ, pode ser um boleto interno, mas em algum momento por a gente não pode oferecer uma reestruturação de uma dívida externa de um parceiro da Creditas, por exemplo? Sei lá, tô viajando.

**Marcelo Rodrigues (Marcelinho):** que eu

**Renato Filippelli:** Eu quero pagar, eu quero pegar,

**Marcelo Rodrigues (Marcelinho):** Папи.

**Renato Filippelli:** pagar uma dívida minha que eu tenho no boteco, que eu bebo quase todo final de semana. Aí eu vou, tenho contrato já, de alguma forma eu vou vou continuar com meu bem em garantia e vou pedir para acreditar pagar aquele contrato e enfim.

**André Nery:** Então eu acho que é porque o cartão, a lápid ali de cartão de crédito, ela é somente ali para parcela, né, tipo para parcelar en vencimento e tudo mais, né? Eu acho que dessa questão de reestruturação é porque geralmente a gente pede reestruturação, a gente quita e cria e pede um valor retorna pro cliente, né? Então eu acho

**Renato Filippelli:** Não necessariamente benefícios a gente não não tem isso também.

**André Nery:** que

**Renato Filippelli:** Ele pode estender o prazo dele, por exemplo, somente sem pegar dinheiro, sabe?

  
  

### **00:18:09**

  

**Renato Filippelli:** É, é

**Eduardo Costa:** É,

**André Nery:** Uhum.

**Eduardo Costa:** eu acho que essauração eh ela é realmente uma reestruturação, né, um top. Então, eu não sei se eh a gente fica pensativo, porque acho que tem dois cenários, né? Tem o cenário que eu acho que é o mais comum, que talvez acho que é o mais comum, né? o cliente vai pagar a parcela, né? Um fluxo que eu só tô acompanhando se o cliente vai pagar a parcela, talvez é mais, é algo que o Marcelinho tá dizendo, para mim isso é um fluxo de cobrança, né? Eu eu até agora só tô esperando ali, tô tô dando, tô olhando para ver se ele paga ou não. Se ele não pagar e a gente decidir criar ali o top e a CCB, aí beleza. Aí realmente isso é uma low application. Mas esse fluxo que eu fico esperando o pagamento, eh, talvez é isso que algumas pessoas pensam que não deveria ser uma L application ainda,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Costa:** só deveria criar a L application quando eu tiver certeza que eu vou gerar um contrato. Eu sei que vocês consideraram isso no passado e aí tem uma questão que tem que gerar uma ID pricing, eu não sei muito bem, mas talvez vale a gente repassar, né?

  
  

### **00:19:21**

  

**Eduardo Costa:** Porque que vocês foram por esse caminho de criar l application desde o começo?

**Filipe Zonatto Gusson:** Cara, eu posso explicar isso porque como quando eu tava fazendo o descover ali da modernização, eu conversei com o Marcelo Onofre sobre, né? H, o pessoal de cartões cria a LAP hoje porque eh em cont, por exemplo, quando vai ser rodado na ativação, ah, existe uma parte que precisa consultar de novo o pricing, né, e pegar as informações para fazer a ativação correta ali, né, e a atualização de alguns dados. Eh, hoje contra que só trabalha é no é é que o banquinho faz o desembolso e depois contra faz ativação, né? Ah, nesse nesse caso. Eh, e mas continuando, eh, hoje contra só relaciona, ã, nessa nesse consumo desse do end point o ID que ele recebe da Lumation, né? Eu não me lembro exatamente onde pode é interest rate, alguma coisa, né, L pring que consome e e contrats pega o ID da lap que tá como que foi da lapinadora, né, e busca lá em pricing. Conversando com o Marcelo, ele falou:"Não precisaria ser assim, né? Então, por isso que, por exemplo, cartões faz eh a criação da LAP logo no fechamento da fatura, né?

  
  

### **00:20:55**

  

**Filipe Zonatto Gusson:** Eles precisam rodar pring, precisam rodar decisioning e precisam manter essas condições por toda todo o ciclo de vida dessa lat, né? Conversando com o Marcelo, o que o que que foi a ideia? até ele até me desenhou aqui um desenho meio deixa eu ver se eu consigo mostrar aqui para vocês

**Eduardo Costa:** É, esse fluxo é uma convenção, né? Porque até então pros demais fluxos fazia sentido, né? Eu começava a low application, external dis sempre a L application, tudo se encaixa bonitinho, né? Aí realmente esse fluxo de cartão é diferente. Então não sei se vocês pensaram em um caminho diferente, né? que eu deixo de seguir a convenção.

**Filipe Zonatto Gusson:** É, é que e é aqui, né, hoje na na eles hoje Hoje na na implência, quer dizer, hoje eles fazem essa consulta aqui, né? Todo esse consumo, não passando CAD ID, né? Passando, mas passando o Lap ID. Ã, pricing retorna o pricing ID, né? Por que eles fazem isso hoje? Porque eles precisam passar, né? Encontra passa o Lap ID aqui, né?

  
  

### **00:22:10**

  

**Filipe Zonatto Gusson:** para esse consumo aqui. Eh, mas o que o Marcelo comentou é existe lá um end point em pricing que tu pode buscar justamente pelo pricing ID que o pricing retorna aqui, né? Então, para fazer a criação da LAP posterior, ã, que até discutindo outras coisas para posterior ao a, cara, me esqueci o que eu ia falar. Fazer a criação da lapimplência.

**Marcelo Rodrigues (Marcelinho):** para para recalcular,

**Filipe Zonatto Gusson:** para fazer a criação da lapalência,

**Marcelo Rodrigues (Marcelinho):** né?

**Filipe Zonatto Gusson:** precisaria mudar contacts e adicionar na lapência ou adicionar alguma convenção, né, consumo da LAP, ã, para passar esse pricing ID ali que é gerado antes da criação, né, porque aí voltando, né, na esteira de first lo e até de top, esse pricing ID ele é sempre gerado depois do da criação da LAP, né? Então, por isso que eh a convenção é usar o o Lateid como eh como referência, né, como link, mas para esse caso de cartão não tem como, né, porque o pricing ID as condições são geradas sempre antes eh da implência de fato, né?

  
  

### **00:23:37**

  

**Filipe Zonatto Gusson:** Então, para mudar isso, teria que mudar tanto contra o consumo quanto ã adicionar alguma referência na LAP para esse torcinadin, né?

**Renato Filippelli:** Dúvida. Marcelinho, naquele documento que você mostrou de responsabilidades ali, eh, eu acho que a questão da fatura do cartão não entraria ali no pós originação, né, hoje da Creditos.

**Marcelo Rodrigues (Marcelinho):** Então você fala gestão da de fatura de controlar essas coisas,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** é cobrança, né? É toda a parte de biling atraso, é tudo aqui.

**Renato Filippelli:** mas

**Marcelo Rodrigues (Marcelinho):** Service

**Eduardo Costa:** Acho que você tá vendo mais como um conceito alto nível, né? Porque na prática não é o time que é na prática

**Renato Filippelli:** é hoje a fatura de cartão não é gerenciada por por esses componentes.

**Eduardo Costa:** é

**Marcelo Rodrigues (Marcelinho):** isso.

**Renato Filippelli:** É um serviço da Pomelo que tem fora da Creditas que não é ciclo

**Eduardo Costa:** No.

**Renato Filippelli:** de o ciclo de cobrança não tá nesse nessa estrutura aí, né?

**Marcelo Rodrigues (Marcelinho):** Isso é que aqui acho que não considera cartão. Isso daqui é a visão eh que o Arel trouxe da de como seria a arquitetura multicanal mais focado lá.

  
  

### **00:24:44**

  

**Marcelo Rodrigues (Marcelinho):** Esse é o ponto. A gente precisa evoluir talvez essa visão para encaixar aqui,

**Renato Filippelli:** Eh,

**Eduardo Costa:** Qual que é um problema que a gente vai ter,

**Marcelo Rodrigues (Marcelinho):** né?

**Eduardo Costa:** né?

**Renato Filippelli:** eh.

**Eduardo Costa:** Talvez daqui algum tempo a gente vai deixar de ter times de iniciativa. A gente talvez não vai ter mais um time de cartão de crédito. Aí a gente vai ter que começar a separar os conceitos. Quem deveria acompanhar o pagamento das faturas? Acho que é nessa linha que o Marcelinho tá dizendo eh e acho que é Tubi mesmo, né? hoje é o próprio time de cartão que desenvolveu um fluxo. Aí seria uma forma de separar o o ciclo de cobrança ou pelo menos o acompanhamento disso. E aí uma vez que esse contexto fala assim:"Olha, não pagou a fatura, alguém tem que reagir a isso e fazer alguma coisa, né? Aí talvez vai ter um outro contexto que ele vai reagir a isso e ele vai de fato criar lá uma low application, uma CCD e tudo mais.

**Marcelo Rodrigues (Marcelinho):** Exato. Porque assim, a gente falou muito das alimentações hoje da plataforma, beleza? Pra gente entregar rápido, mas a longo prazo a gente tem que começar a ver qual que seria a solução ideal.

  
  

### **00:25:48**

  

**Marcelo Rodrigues (Marcelinho):** Não que a gente vai atingir necessariamente isso, mas o que seria o ideal do ponto de vista de até disso daí da estratégia a longo prazo, que não vai ter time, vai desalocar, eh vai ter muita coisa com IA e tudo automático. Se a gente não tiver algo pronto aqui, funciona, inclusive plataformizado, eh, vai gerar complicações mesmo, porque vai ter um time de catelhor mínimo, né, eu entendo, no futuro, né, também não consegue dar tração para cobrar de ponto a ponta. Aí não sei, vai ser uma abordagem, é o ponto de discussão também vai servicing vai ser diluído, vai fazer parte do time de produto também. A princípio nesse desenho não, ele ainda tava mantendo o servicing como algo separado. Então pra gente entender e discutir lá, tá?

**Eduardo Costa:** Inclusive, por que que o Felipe fez o estudo,

**Renato Filippelli:** Bo

**Eduardo Costa:** né, de como as coisas estão hoje e como ficaria numa arquitetura nova. No fim, o que é gerado de contrato é um topup editivo. E aí, hoje o time que está olhando para o novo padrão, nova arquitetura de contratos de top e outras reestruturações, é o mesmo time, né? Esse time de reestruturação. Então, talvez daqui algum tempo não vai existir mais um time de cartão e esses blocos vão sendo separados e vai ajudar muito que o mesmo time que hoje cuida de um fluxo que você gera lá um top quitativo, ele sabe cuidar do top aditivo cartão, né?

  
  

### **00:27:19**

  

**Eduardo Costa:** E aí, eh, hoje, como as estruturas estão separadas, né, porque quando o projeto de cartão foi feito, o orquestrador, arquitetura nova tá, tava sendo feito no exomo, né? Então era difícil um esperar o outro. Aí um dos estudos que o Felipe tá fazendo é exatamente entender as diferenças, entender o que que precisaria fazer para padronizar a arquitetura, o esforço disso e se a gente vai fazer isso agora, né, revisitar isso. Talvez a gente só vai gerar de fato esse material, tomar algumas decisões, mas vai ficar como dep. Mas acho que de a forma positiva é que a gente tá eh compartilhando mais, sabe, sobre esse fluxo para não ficar tão específico no time de cartões. Yes.

**André Nery:** Sim, boa. E e acho que uma provoca queria trazer também, eu acho que a questão da Lap ela olha muito produto, né? Ela ela tá muito em tricolar o produto, como ela vai seguir. E hoje, como a gente tá fazendo evoluções até para abertura de linha de crédito, né, né? Mais abertura, eu acho que também deveríamos tentar tipo evoluir a LAP para isso, né? Porque daqui a pouco as coisas serão serão muito simples assim. Eu eu pedi um top quando tu tenta ali de uma linha de crédito ou algo do tipo, né?

  
  

### **00:28:37**

  

**André Nery:** Então eu vejo que assim pra gente seguir também com com a padronização ali da Lap, né, também olhar que agora a gente não trabalha mais com gestão de empréstimo e sim com uma abertura de crédito ali pro cliente, né?

**Marcelo Rodrigues (Marcelinho):** Então, esse é o ponto que de conflito aqui, porque até então a esteira ainda tem muito essa questão do produto, né? A gente tem workflows independentes.

**André Nery:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Quando você fala em alto, é um fluxo específico de alto com várias visualizações, home separado e assim por diante. Acho que não tem muito como fugir disso, na verdade. O ponto é que eu acho que a gente tá resgatando, não sei se você lembra, André, lá na época quando a gente estava em Lopap, tinha o assunto de limites, um produto de limites que sempre foi um desejo,

**André Nery:** Uhum.

**Marcelo Rodrigues (Marcelinho):** como se fosse um balde de limites que você compõe auto home, põe tudo junto, você chega no limite X e aí você consegue pagar outras coisas.

**André Nery:** Sim. Spoiler, a gente tá com iniciativas dessas para para tocar,

**Renato Filippelli:** É,

**Marcelo Rodrigues (Marcelinho):** Voltando,

**Renato Filippelli:** é, é,

**André Nery:** hein?

  
  

### **00:29:32**

  

**Renato Filippelli:** é isso que eu tô,

**Marcelo Rodrigues (Marcelinho):** né?

**Renato Filippelli:** que eu acho que isso aí a não morreu não.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Renato Filippelli:** E tá mais quente do que nunca.

**Marcelo Rodrigues (Marcelinho):** Exato.

**André Nery:** Uhum.

**Renato Filippelli:** Não.

**Marcelo Rodrigues (Marcelinho):** Mas esse é o ponto que a gente precisa conversar ali no no estratégico, porque assim, até então a gente tá fazendo o fluxo independente, beleza? Mas a gente não tá amarrando e esse processo da continuidade, quem que vai registrar esse limite? Eu entendo que essa questão do limite, por exemplo, ela é uma coisa unificada que não existe. Onde que eu armazeno isso? Porque cada um vai ter sua lapo, independente, entendeu?

**André Nery:** Uhum.

**Marcelo Rodrigues (Marcelinho):** Enfim, acho que deu para pra gente levantar e alinhar bem assim várias coisas mesmo.

**André Nery:** Sim, sim.

**Eduardo Costa:** Mas você, você, talvez o André e o Igor que participaram mais do projeto de cartões, não sei se a Camila também, mas isso que o Felipe trouxe dessa ideia de eh pricing ID e tal, mudar, vocês v algum problema se a gente seguisse nessa abordagem? Isso teria algum outro impacto assim, só questão de refazer os fluxos, ajustar em em vários lugares também?

  
  

### **00:30:38**

  

**André Nery:** A abordagem seria da gente criar a AP apenas quando dá em

**Eduardo Costa:** É,

**André Nery:** diferencia.

**Eduardo Costa:** aí tipo contrax vai ter que se adaptar para isso. Talvez credit card vai ter que gravar esse pricing aí de algum

**André Nery:** Uhum.

**Eduardo Costa:** lugar para isso ficar eh intermediário, sabe? Eu eu eu acho que no era a ideia desde o começo, né? Talvez a gente não seguiu por limitações, então a gente só tem que entender o esforço de desse se ajuste.

**André Nery:** Boa. Eu acho que é é algo pra gente validar aqui o esforço e tudo mais, porque eu lembro que teve discussões muito do Dias que participou bastante, né, sobre a questão da Lapo mais e aí foi seguimos essa abordagem para ter para ter tanto esses essas informações da da de pricing e tanto pra gente chegar lá em BSP Contex, né, para gerar e tudo mais. E também eu acho que teve, tô tentando lembrar, mas eu não eu não não lembro em específico assim do que porque chegamos neste ponto, mas eu acho que a gente pode levantar aqui alguns pontos de como o que poderia o que poderíamos ajustar do lado de credit card para seguir esse fluxo. A gente conversar com o time de pricing para ver se se a gente entende eh se se é viável também, né?

  
  

### **00:31:59**

  

**André Nery:** Porque a gente tem que honrar com o plano de parcelas que a gente colocou ali na fatura do cliente e ele não pode ser regerado quando chegar em BSP contracts ou algo do tipo. Mas eu

**Filipe Zonatto Gusson:** É, mas é aquilo que eu é aquilo que eu falei, né?

**André Nery:** posso

**Filipe Zonatto Gusson:** Eh, conversando com o Onofre, o ID que é passado lá pode ser qualquer coisa, né? Pode ser um Lap ID,

**André Nery:** Uhum.

**Filipe Zonatto Gusson:** pode ser um C ID, pode ser, tu pode botar o nome do cliente, tu pode botar o que tu quiser, né?

**André Nery:** Boa.

**Filipe Zonatto Gusson:** eh lá e vendo o fluxo ali,

**André Nery:** Ah.

**Filipe Zonatto Gusson:** eh, né, durante a investigação, cara, a Láp era só usada para isso, né, para esse contexto em si, para ter o tracing, justamente, né, para manter essa esse parcelamento que vocês mostram na fatura ali pro cliente,

**André Nery:** Угуm.

**Filipe Zonatto Gusson:** né, para manter sempre o mesmo Mm. o mesmo cara, porque lá em Contrax é é o único é a única forma de identificação, né? É identificado pelo LPID, né?

  
  

### **00:33:01**

  

**Filipe Zonatto Gusson:** Mas existe sim um end point lá que é justamente o get simulation by by pring né tu passa de priceing que eles retornam que vocês já estão salvando lá né só tem que em cont mudar a forma de buscar isso, né? e também na Lap começar a passar isso, né?

**André Nery:** É, mas se a gente gerar a lap na inadiplência, nada impede da gente persistir, né? Fazer o pet na lap com as informações de price, né? Com price e tudo mais.

**Eduardo Costa:** É,

**Marcelo Rodrigues (Marcelinho):** É, é que você não vai

**Eduardo Costa:** hoje tem dois campos de condição lá, né? Tem tipo o valor máximo aprovado e o valor que foi selecionado e vai ser considerado na no contrato a proposta. Essa simulação de pricing é exatamente os valores que a gente vai usar no contrato.

**André Nery:** Uhum.

**Eduardo Costa:** Então seria gravar lá no condition da tem,

**André Nery:** É,

**Eduardo Costa:** dá para gravar o price lá.

**Filipe Zonatto Gusson:** É,

**André Nery:** é porque a gente só traz um um plano de parcelas pro cliente.

**Filipe Zonatto Gusson:** já tem lá M.

**André Nery:** A gente não traz vários planos de parcelas. a gente traz o ali, tipo, se você não pagar, você vai ter um empréstimo em tais condições e tais parcelas.

  
  

### **00:34:06**

  

**André Nery:** E aí a gente utiliza essa esse plano de parcelamento para gerar o contrato.

**Filipe Zonatto Gusson:** É, no caso viraria o condition e o max condition, né?

**André Nery:** Uhum.

**Renato Filippelli:** Eu tenho dúvidas ainda de questão de negócio, tá gente? Para mim, o cliente poderia pedir, fazer o que quiser com esse valor em aberto, até pedir mais dinheiro, se for capaz, sabe?

**André Nery:** do da

**Renato Filippelli:** Então, é,

**Marcelo Rodrigues (Marcelinho):** Mas é mas que eu

**André Nery:** fatura.

**Renato Filippelli:** eu não quero eu não quero pagar minha fatura.

**Marcelo Rodrigues (Marcelinho):** fico

**Renato Filippelli:** Ah, põe num bom tante que eu devo aí. Ah, eu vou pegar mais R$ 100 para isso. Opa, tô feliz.

**Marcelo Rodrigues (Marcelinho):** uma confirmação

**André Nery:** Eh, eu acho que num futuro,

**Marcelo Rodrigues (Marcelinho):** Так.

**André Nery:** com a gestão de limites que que essa iniciativa tá vindo, possa ser que isso aconteça. O cliente o cliente ele vai conseguir, tipo, com o limite que ele tem de crédito mandar para alto e fazer tudo mais, gerar um empréstimo com base nisso. Mas o nosso produto não impede que o cliente eh não prevê que o cliente receba algum valor com base nessa inadiplência,

  
  

### **00:35:12**

  

**Renato Filippelli:** Mas por que não não é uma estruturação?

**André Nery:** porque é um outro contrato que ele não e ele não assina esse contrato de inadiplência. Quem assina é um é um cai para um e-mail da Acreditas que própria Acreditas assina esse esse esse eh esse contrato de de aí que se torna

**Renato Filippelli:** Não, tudo bem. Se tiver valor a receber,

**André Nery:** Ja.

**Renato Filippelli:** eu assino o valor que eu tenho a receber, sabe?

**Marcelo Rodrigues (Marcelinho):** É

**Renato Filippelli:** Para mim é flexível o bastante nesse. Eu eu como cliente posso fazer qualquer operação dentro do meu da minha garantia.

**Marcelo Rodrigues (Marcelinho):** mesmo.

**Renato Filippelli:** Eu eu acho que a gente não tá tão preparado para isso, mas eu escuto muito isso, por exemplo, de Lu, da Gabi, toda vez que a gente vai falar Yeah. Ah, é bem focado nesse ponto, sabe? Aí,

**Marcelo Rodrigues (Marcelinho):** Mas eu

**Renato Filippelli:** será que qual que é o gap que a gente não tá de fato atendendo o que acreditas quer mesmo ou a gente tá faseado?

**Marcelo Rodrigues (Marcelinho):** entendo.

**Renato Filippelli:** É, é mais nesse pensamento que eu que eu fico.

**André Nery:** Assim, pelo que a gente escuta aqui de cartão de crédito, eu acho que não tem previsão de um cliente não pagar a fatura e receber um valor a mais caso ele ele queira ali, né?

  
  

### **00:36:18**

  

**André Nery:** Tipo, ah, deixa de pagar minha fatura, fam o empréstimo e eu recebo um valor por cima. Nesse caso, ele pediria um top, porque a linha o o credit line, né, a linha de crédito, ela tá aí para isso, tanto para utilizar na cr do cartão de crédito, caso o cliente queira também um top ali com base na linha de crédito que ele que ele abriu,

**Renato Filippelli:** É por isso para mim é a mesma coisa,

**Marcelo Rodrigues (Marcelinho):** Mas é uma operação bem curta, não

**André Nery:** é porque não são tipo meio que independentes,

**Renato Filippelli:** né?

**Marcelo Rodrigues (Marcelinho):** é

**André Nery:** né? Tipo ali na fatura é o fluxo da fatura em si.

**Marcelo Rodrigues (Marcelinho):** isso?

**André Nery:** Agora se ele quer um topup já é um fluxo já apartado que não tem relação ao cartão de crédito em si.

**Marcelo Rodrigues (Marcelinho):** Mas não é curtinho. Quanto tempo que demora essa operação?

**Renato Filippelli:** Mas

**Marcelo Rodrigues (Marcelinho):** Desde que você percebeu do momento que a fatura precisa criar a operação e ela

**Renato Filippelli:** acho que é fechamento de fatura mesmo, né? Né?

**André Nery:** O eh a LAP é a LAP nasce no fechamento da fatura

  
  

### **00:37:04**

  

**Renato Filippelli:** De cartão,

**Marcelo Rodrigues (Marcelinho):** finalizar?

**Renato Filippelli:** sei lá, 7 ou 7.

**André Nery:** e no dia seguinte que ele não pagou, tipo meia-noite, meia 50 já se gera o o E ele não pagou já se gera o contrato de AE.

**Marcelo Rodrigues (Marcelinho):** Então, e aí, quanto tempo? é coisa de segundo,

**André Nery:** É questão te

**Marcelo Rodrigues (Marcelinho):** entendeu? O lifetime do produto é de segundos. Não faz sentido misturar uma coisa com a outra, Renato.

**Renato Filippelli:** Não. E calma. Eu não paguei a fatura.

**Marcelo Rodrigues (Marcelinho):** Tipo,

**Renato Filippelli:** Eu tenho um valor devendo. Eu quero além disso pedir mais

**Marcelo Rodrigues (Marcelinho):** tudo bem,

**Renato Filippelli:** dinheiro.

**Marcelo Rodrigues (Marcelinho):** você primeiro desses 2 segundos já abriu para você a fatura e você pode negociar em cima na

**Renato Filippelli:** Não, eu tenho um boleto que eu sei que não vou pagar.

**Marcelo Rodrigues (Marcelinho):** sequência.

**Renato Filippelli:** Eu já quero fazer alguma coisa com aquele valor. Eu como

**Marcelo Rodrigues (Marcelinho):** Sim. Tudo bem, mas ele já abriu para você,

  
  

### **00:37:47**

  

**Renato Filippelli:** cliente

**Marcelo Rodrigues (Marcelinho):** aí você renegocia aquela abertura automática. Pronto, a mesma coisa. Qual a diferença?

**Renato Filippelli:** não entendia só sua parte,

**Marcelo Rodrigues (Marcelinho):** O boleto, imagina que eu não paguei, certo? Eu vou gerar já em cara em questão questão de segundos,

**Renato Filippelli:** Marcelinho.

**Marcelo Rodrigues (Marcelinho):** ele vai rodar todo esse fluxo, aprovar e vai me gerar já o pagamento lá. Aí eu entro no site e falo:"Não, eu quero pagar agora tal coisa, eu quero mudar essa condição". Você vai lá e cria uma reneg em cima.

**Renato Filippelli:** Então, mas o caso aqui, a fatura fechou segunda-feira, eu tenho até sexta que vem para pagar.

**Marcelo Rodrigues (Marcelinho):** Beleza. Você pode mexer ainda, né?

**Renato Filippelli:** É isso que eu tô falando,

**Marcelo Rodrigues (Marcelinho):** Sim, mas aí você faz uma reneg,

**Renato Filippelli:** porque a LAP já tá viva com o valor do

**Marcelo Rodrigues (Marcelinho):** certo? Você vai fazer uma reneg, não vai?

**Renato Filippelli:** da fatura em

**Marcelo Rodrigues (Marcelinho):** Sim. Beleza?

  
  

### **00:38:35**

  

**Renato Filippelli:** aberto

**Marcelo Rodrigues (Marcelinho):** Aí o ponto que você tá falando é de segurar essa operação enquanto tiver um fluxo aberto de renegociação.

**Renato Filippelli:** de abrir uma proposta com esse valor entrando numa garantia. Yeah. ee poder possibilitar ele de pedir um valor a mais ou fazer alguma operação dentro desse desse contexto, sabe?

**André Nery:** É igual eu pedi uma reestruturação de de top, tipo de fchila, eu quero reestruturar a minha fatura e receber um valor a mais. É tipo isso,

**Renato Filippelli:** Ne.

**Marcelo Rodrigues (Marcelinho):** É, mas para mim eu não vi a diferença.

**André Nery:** né?

**Marcelo Rodrigues (Marcelinho):** Qual que é a diferença? Não parece mais simples até tecnicamente? Deixa rodar em questão de segundos, abre lá para ele. Ah, não, eu queria renegociar essa parada. Vai lá, clica em renegociar. Pronto. E você gera uma outra RENG, segunda Reneg. Acho que fica mais simples esse ponto. Mas enfim, acho que esse é um detalhe de negócio ali, né?

  
  

### **00:39:28**

  

**Eduardo Costa:** É,

**Marcelo Rodrigues (Marcelinho):** O que eu

**Eduardo Costa:** a gente gostaria de ir pro caminho que enquanto a fatura tá aberta e pode ter n opções a serem feitas,

**Marcelo Rodrigues (Marcelinho):** queria

**Eduardo Costa:** não criar o application ainda, né? Se no futuro, nesse período, a gente criar um caso de uso que possa criar algo, tal, é beleza, vai lá e cria o application. Mas eu acho que enquanto não tiver um processo de de intenção de fato de gerar um contrato alterar, a gente não deveria gerar l application, né? Eh,

**Marcelo Rodrigues (Marcelinho):** isso.

**Eduardo Costa:** mas eu entendo que pode ter um cenário no futuro que enquanto o cliente tá com a fatura aberta, a gente vai dar n opções para ele. Aí a gente teria que implementar essas n opções, né? Talvez para esses casos aí, beleza. Se ele clicar em algo lá, a gente vai lá, vai criar uma application nova.

**Marcelo Rodrigues (Marcelinho):** É que eu acho que tem outro ponto que eu queria só comentar aqui então para não perder esse espaço, que é a questão do produto que até o Edu levantou. A gente tá usando Cred, mas isso é fácil porque hoje só tem autoecit. A gente não, mesmo que a gente tiver um limite, a conta de limite, eu não vou conseguir mexer no Credit Carb em qualquer produto.

  
  

### **00:40:33**

  

**Marcelo Rodrigues (Marcelinho):** Eu vou mexer no produto que ele foi contratado, certo?

**André Nery:** Isso que o cartão é

**Marcelo Rodrigues (Marcelinho):** Eu vou ter que escolher um produto para seguir isso que já estão vinculados.

**André Nery:** vinculado,

**Marcelo Rodrigues (Marcelinho):** Exatamente. Eu não tenho vínculo em dois produtos diferentes do cartão hoje.

**André Nery:** certo?

**Marcelo Rodrigues (Marcelinho):** Certo?

**André Nery:** E e hoje nenhum cliente vai ter dois cartões, um para auto e um para home. Tipo assim, se ele vai ter um para garantia e e é este é o que tá previsto.

**Marcelo Rodrigues (Marcelinho):** Então aí o complicado é isso.

**André Nery:** Ah,

**Marcelo Rodrigues (Marcelinho):** Imagina todo o sistema reagindo com productora ele vai ter que ficar fazendo várias outras checens adicionais para ver se é do produto dele.

**Eduardo Costa:** Eu não.

**André Nery:** é. E e uma coisa que agora que você falou sobre o próprio de Type é acho que é acendeu este alerta, né, também tipo assim, pô, a gente vai criar LAAP e vai tá como cred, mas o que é para home e o que é para alto fica um pouco também difícil de entender. A gente criou esse Credit Card Bill pra gente não diferenciar, não se assemelhar como Autopap, porque também seria difícil para entender e tudo mais.

  
  

### **00:41:25**

  

**André Nery:** Eu acho que também a gente precisa fazer algumas evoluções nesse nesse próprio título e tudo mais. E um outro ponto também é que home passa pro BSP Contracts, então logo não há necessidade de ter uma lap, né? Porque a gente não vai passar pro BSP Contracts, mas a gente precisa de um de um de um Low ali de plataforma,

**Eduardo Costa:** Ah.

**André Nery:** um ID de plataforma, né, pra gente ter essas informações.

**Eduardo Costa:** É porque a gente quer padronizar as esteiras.

**André Nery:** Mhm. No.

**Eduardo Costa:** E hoje padronizar ela significa ter uma low application. Eh, acho que tem que discutir essa parte. Eh, mas aí eu eu acho que a gente tem que tentar mudar sim o producte. Eh, eu acho que o que minimiza é que hoje tudo que é pós originação tá certa, é tudo alto, tal. Então, não existe produto, cartão lá. Vira um a CCB vira um produto alto e tem uma marcação lá de cartão lá. Eh, e eu concordo que vai ser um auto, vai ser uma reestruturação, vai ser um top, vai ser um aditivo, mas de alguma forma tem que saber que aquilo originou por um fluxo de cartão. Hoje não existe uma forma de fazer isso. Então, acho que tem que tá inserido aí talvez em estudo, Felipe, como é que seria essa identificação se a gente mudar o producte, né?

  
  

### **00:42:41**

  

**Eduardo Costa:** Porque acho que não basta porque um topup aditivo, porque se amanhã a gente quiser fazer um topup aditivo, onde a gente paga o cliente na mão, aí a gente não vai já não vai saber

**Filipe Zonatto Gusson:** É o no no estudo que eu fiz ali,

**Eduardo Costa:** diferenciar.

**Filipe Zonatto Gusson:** eu trouxe a possibilidade de ter um novo operation type, né, algo como credo, né, algo, alguma coisa do tipo, né, até porque o Aurélio tinha dado uma sugestão até e abrir isso como um debate lá no canal de Prodtec que a ideia seria ter um atributo na lap a mais para fazer essa identificação, né? Mas aí é um atributo a mais que long proposal autoe equity lo e bspat teriam que validar para saber se é um auto equity ã de reestruturação ou fulon realmente ou se é uma operação de de cartão, né? Então eu na proposta mais idealizada lá, né, a ideia era justamente ter um operation type distinto, né, e trabalhar com esse cara. M.

**André Nery:** Na lap a gente tem um source, tipo quando a gente gera um produto, porque toda vez que a gente assim alto, quando a gente cria uma aplication, a gente tem um source, né? na Lap não temos

  
  

### **00:44:04**

  

**Eduardo Costa:** Não, não,

**André Nery:** isso.

**Eduardo Costa:** a gente ainda depende do de acquisition para conseguir identificar a origem do do da proposta, né?

**André Nery:** Uhum.

**Eduardo Costa:** Mas eu acho que eu gosto da ideia de evoluir de alguma forma lá um tipo de operação, né?

**André Nery:** Ja.

**Eduardo Costa:** Tem que tá dentro de reestruturação, dentro de algo próximo ali ao top que tem hoje, porque eu acho que a gente tem que refletir muito o que a área de negócios eh usa, né, os termos, né? E hoje todo mundo fala que essa operação ela é um top aditivo de alta de cartão. Então, todas as reuniões eles falam dessa forma.

**Filipe Zonatto Gusson:** É, mas é que é um aditivo diferente, né? Não é,

**Eduardo Costa:** Isso

**Filipe Zonatto Gusson:** não é,

**Marcelo Rodrigues (Marcelinho):** Express.

**Filipe Zonatto Gusson:** é tipo, a gente não, eu acho que a gente não precisa mapear necessariamente.

**Marcelo Rodrigues (Marcelinho):** Ч.

**Filipe Zonatto Gusson:** ente no nosso sistema como como um aditivo, né? A identificação disso

**Marcelo Rodrigues (Marcelinho):** É,

**Filipe Zonatto Gusson:** daí vai ter que ser

**Marcelo Rodrigues (Marcelinho):** e talvez siga até um workflow diferente.

**Eduardo Costa:** Não vai ter com

**Marcelo Rodrigues (Marcelinho):** Não sei.

  
  

### **00:45:02**

  

**Filipe Zonatto Gusson:** workflow diferente.

**Eduardo Costa:** certeza.

**Filipe Zonatto Gusson:** Não tem como usar o workflow que a gente tem hoje porque é como eu falei,

**Marcelo Rodrigues (Marcelinho):** É,

**Filipe Zonatto Gusson:** né? É uma estrela completamente automática.

**Marcelo Rodrigues (Marcelinho):** exato. É, aí aí acho que esse é o ponto.

**Filipe Zonatto Gusson:** semi, né?

**Marcelo Rodrigues (Marcelinho):** Operation Type é um bom decisor, realmente ele hoje ele já faz isso, né?

**André Nery:** A ideia é centralizar eh incluir as lápis de praticar nesse pescilador também.

**Marcelo Rodrigues (Marcelinho):** Isso. Só que assim um refractor em geral, né? A gente não usar esse produto de type,

**André Nery:** Uhum.

**Marcelo Rodrigues (Marcelinho):** usar talvez até do produto só com um operation type diferente,

**André Nery:** Uhum.

**Marcelo Rodrigues (Marcelinho):** né? Então ele deixa de ser credit card Bill vira autoe act só com um operation type específico de credit card e ele vai entrar no fluxo normal e você parametriza pelo orquestrador mesmo.

**Eduardo Costa:** A ideia é que qualquer low application que passar por um fluxo de orquestração padronizado.

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Costa:** Claro que cada cenário vai ter um workflow diferente.

  
  

### **00:45:57**

  

**Marcelo Rodrigues (Marcelinho):** Isso aí.

**André Nery:** Beleza.

**Eduardo Costa:** vai ter que refaturar para ele por esse caminho algum dia.

**Marcelo Rodrigues (Marcelinho):** Eu

**Filipe Zonatto Gusson:** O o Felipelli quer porque quer que o cara pegue mais dinheiro,

**Marcelo Rodrigues (Marcelinho):** tô achando que ele tá aí crente por uma brecha

**André Nery:** Eh, vem para trás de Carf,

**Marcelo Rodrigues (Marcelinho):** aí,

**Filipe Zonatto Gusson:** pois, né?

**André Nery:** Renato.

**Filipe Zonatto Gusson:** Yeah.

**André Nery:** Да.

**Marcelo Rodrigues (Marcelinho):** fazer que nem o pessoal que fica pedalando. Por isso que é um ponto do top que eles verificam isso. A pessoa fica pedalando. Ah, eu vou renegociar. Aí renegocia e empurra pra frente e não paga e tem a carência da primeira parcela lá de 60 dias. Aí a renegocia de novo mais 60 dias e aí você não paga.

**André Nery:** Nossa,

**Marcelo Rodrigues (Marcelinho):** Então as regras é o

**André Nery:** bem pensado.

**Marcelo Rodrigues (Marcelinho):** seguinte.

**Eduardo Costa:** Ó, a gente para pensar em próximos passos. Eu acho que o bom é que esse estudo que o Felipe fez tá em uma boa hora, eh, porque ele conta exatamente disso, como é hoje, como deveria ser na nova estrutura, tal, onde que teria que mudar.

  
  

### **00:46:55**

  

**Eduardo Costa:** Eh, você aí sobre o esforço disso, você acha que precisa de ajuda de mais pessoas, Felipe, pra gente ter uma ideia de esforço, time de cartões,

**Filipe Zonatto Gusson:** Cara,

**Eduardo Costa:** validar alguma coisa?

**Filipe Zonatto Gusson:** vai ter que envolver o time de cartões. É, é impossível. Eu acho que só o time de Nery implementar isso,

**Eduardo Costa:** Boa.

**Filipe Zonatto Gusson:** porque, cara, eu penei para entender, quer dizer, para entender não, para ledger. Tem, eles têm cartões, têm uma lap própria, né, que é o Ledger Record ali, que eles usam como uma lap própria, né? E cara, eu não sei se simplesmente dá para tirar esse lader record do fluxo de de cartão, se tem que manter ele, mas não manter a alteração de status que ele que eles fazem, né? A máquina de status que eles mantém esse LER Record. Inclusive, a proposta que eu fiz ali era manter o LER Record, mas tipo fazer com que ele nasça já meio que concluído, né? Que ele só seja usado eh para não, tipo, mas ser concluído para que não dispar os fluxos dentro do top CADCAD para questão de assinatura, né?

  
  

### **00:48:02**

  

**Filipe Zonatto Gusson:** Que tudo isso seja disparado pelo orquestrador, né? Essas alterações ali pela interação com a LAAP, mas vai ter que ter ajuda de pessoal de alguém de cartões ali que entenda desse fluxo, né? essas entidades daí, pelo menos tá detalhado.

**André Nery:** Boa, boa. Não, pode contar com a gente. E e uma coisa que a galera de Amandita e Camis me corrigam, mas eu acho que o LED a gente utiliza para duas funções. B que é para persistir o o contrato da Lap de origem, né? E o Longro pedir porque precisa pra política. E o outro é para quando gerou a LAP filha, né, da da CC do do cartão de crédito, nós também persistimos ela, né, para ter mais ter controle. E aí é para isso. Eu tava olhando que até nossas tabelas de de statements a gente persiste o price send lá na tabela de statement quando a gente cria fatura. Então eu acho como fica aqui acho que tudo pra gente ver tipo o esforço, né, de como de como a gente pode evoluir aqui do lado da Lap, né, tipo não gerar no momento da criação da fatura e sim da plenar aqui do nosso lado, né?

  
  

### **00:49:15**

  

**Amanda Ogoshi:** É, tem toda aquela questão que a Ledger usou, chegou, na verdade foi criado como um registro, né, só das das CCDs, enfim, mas acabou virando muito mais porque tem muito dado pendurado lá, né? E aí eu acho que é essa questão assim de da gente conseguir enxugar o que ela faz ali para limitar justamente qual era o propósito original dela, né?

**Filipe Zonatto Gusson:** É,

**Camila Venancio:** É,

**Filipe Zonatto Gusson:** esse é o maior. Так.

**Camila Venancio:** hoje a gente usa muito ela também para ver para identificar os LAN, porque a gente ouve alguns eventos de LAN, eh, por exemplo, de inadimplência, eh, que saiu da da inadimplência e a gente usa a tabela de ledger para identificar se aquele lowa ele tá relacionado ao cartão de crédito, né? Aí ele, a gente busca lá na L para ver se encontra o ID, o Low Group dele para ver se ele é um um low atrelado a um cartão de crédito ou não.

**Eduardo Costa:** Tá?

**Camila Venancio:** Yeah.

**Eduardo Costa:** Então acho que o Felipe pode compartilhar esse estudo que tem até agora com o time de cartões pro pessoal validar, a gente chegar tentar identificar pontos que podem gerar problemas e aí ter uma ordem de esforço, porque uma das possibilidades é que o time de estruturação e estruturação ele atue nisso inclusive, né?

  
  

### **00:50:41**

  

**Eduardo Costa:** ele faça essa adaptação desse fluxo pro novo padrão. Vai passar por priorização, mas a gente tem que saber o esforço. É, aí eu acho que em paralelo isso vale só a gente retornar ali na trado, né? O que que a gente entendeu aqui? Todo mundo concordou e os próximos passos. Acho que tem algumas pessoas acompanhando a tradu mesmo. Mas eu já falei para ela que uma preocupação que ela tinha e a gente tá identificando essa operação com produto de cartão era a gente mudar isso e afetar alguns fluxos de pósoriginação. Mas eu já falei para ela que em pós originação já tá correto, né? Se a gente for ajustar algo que vai afetar só a originação. Mas é isso. Vocês entendem? Tem algo mais? Não.

**Marcelo Rodrigues (Marcelinho):** Acho que isso só essa questão do gap ali que a gente falou, né? Eh, não tá dentro da L application, onde que ele pode colocar, né, esse followup aí de atraso para ver se o cliente atrasou alguma parcela para gerar

**Eduardo Costa:** É,

**André Nery:** Ah,

**Marcelo Rodrigues (Marcelinho):** lápida.

**André Nery:** boa.

**Eduardo Costa:** acho que natural é virar um fluxo autônomo de cartão, mas vai ter que entender.

  
  

### **00:51:57**

  

**Marcelo Rodrigues (Marcelinho):** Uhum.

**Eduardo Costa:** E não dá pra gente parar e ah,

**Marcelo Rodrigues (Marcelinho):** Isso.

**Eduardo Costa:** vamos entender isso como ficaria no contexto de cobrança, tá? Não, aí não.

**André Nery:** Eh,

**Marcelo Rodrigues (Marcelinho):** Eh, porque assim, do ponto de vista ali, o uso do temporal, o tempor é o que tem por trás do orquestrador, né? Dá para você usar e não precisa ser do orquestrador, tá? não é exclusivo o uso do orquestrador nele. Só que aí tem que ter uma gestão de algum serviço fazendo uso do tempo. Ele realmente ajuda. Você consegue colocar lá e fala espede 30 dias ou quando receber esse evento aqui você reage. Mas também não sei se precisa de tudo isso, se o fluxo é bem simpleszinho, só de início, né? Ele ajuda muito na máquina de estado, né? Nessa coisa. Bom, é isso. Acho que a gente já deu uma ajustada aí no fluxo e agora a gente a gente vê aí, né, Filipe? Precisar de algum apoio aí, dá um toque aí também. Vai falando então.

**Eduardo Costa:** Ô Marcelinho,

**André Nery:** Beleza.

**Eduardo Costa:** você pode postar lá um resumo na prédio do que a

**Marcelo Rodrigues (Marcelinho):** Uhum. Pode deixar. Posto lá.

**Eduardo Costa:** gente se alinhou aqui. Próximo passo.

**Marcelo Rodrigues (Marcelinho):** Fechado. Combinado. Valeu, pessoal. Obrigadão, viu?

**Eduardo Costa:** Valeu.

**André Nery:** Valeu,

**Eduardo Costa:** Tá bem.

**André Nery:** galera.

**Eduardo Costa:** Yeah.

**Filipe Zonatto Gusson:** Valeu.

**Marcelo Rodrigues (Marcelinho):** Até mais.

**Amanda Ogoshi:** Valeu,

**Filipe Zonatto Gusson:** Valeu, pessoal.

**Amanda Ogoshi:** galera.

**André Nery:** Ja.

  
  

### **A transcrição foi encerrada após 00:53:11**

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
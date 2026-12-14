# ð Anotações  

 18 de jul. de 2025

## Reestruturações - Alinhamento ProdTech

Convidados [Valdeli Moscatelli](mailto:valdeli.moscatelli@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Andrew Edberg](mailto:andrew.edberg@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [Cezar Gabriel Heinen Zaleski](mailto:cezar.zaleski@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcelo Lucio Onofre Nogueira](mailto:marcelo.nogueira@creditas.com) [Pedro Correia](mailto:pedro.correia@creditas.com) [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Miriam Komatsu](mailto:miriam.komatsu@creditas.com) [Victor Barros Maciel](mailto:victor.maciel@creditas.com) [Hudson Silva](mailto:hudson.santos1@creditas.com) [Cintia Soares Da Silva](mailto:cintia.soares@creditas.com)

Anexos [Reestruturações - Alinhamento ProdTech](https://www.google.com/calendar/event?eid=NTJ0aWhwMTE5bHJiODIwMGI3ajAyb25pbXYgYW5hLmx1Y2lhQGNyZWRpdGFzLmNvbQ) [(WIP) - Reestruração de Empréstimos](https://docs.google.com/document/d/1gc0pMiX29Amvn_q2pFelKpIv4k5G6QAFTfVM7eYDgVM/edit?usp=drivesdk) 

Registros da reunião [Transcrição](?tab=t.sal6bd31uhz8) 

  

### Resumo

Ana Lucia, Victor Barros Maciel, Aurelio Saraiva, Pedro Correia, Cezar Gabriel Heinen Zaleski, Andrew Edberg, Hudson Silva, Renato Zannon, Gabriela Marques e Valdeli Moscatelli discutiram a criação de um componente centralizado para reestruturação de empréstimos, que abrangeria tanto clientes adimplentes quanto inadimplentes, para otimizar as regras e processos, unificando a gestão de CCBs. As principais decisões abordaram a necessidade de definir um "dono" para o novo componente, a responsabilidade das unidades de negócio pelas regras de risco e a priorização das iniciativas de collections em paralelo com a nova arquitetura de longo prazo, com Gabriela Marques propondo que o tema seja melhor organizado e que as métricas de sucesso sejam definidas.

### Detalhes

  - **Fronteiras e Regras de Renegociação** Ana Lucia destacou a fronteira "cinzenta" entre 'collections' (inadimplentes) e 'fins' (adimplentes) nas renegociações. Ela observou que as regras atuais são limitadas e "chumbadas", e a discussão visa aumentar o volume e a inteligência dessas regras ([00:01:25](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.5ckfmacjhy3j)).
  - **Reestruturação de Empréstimos** Ana Lucia explicou que a reestruturação de empréstimos engloba todas as alterações em um contrato após o desembolso, incluindo renegociações. Ela enfatizou a necessidade de uma arquitetura que suporte a reestruturação para clientes adimplentes e inadimplentes, diferenciando-a das ferramentas atuais, como a renegociação avançada no "Recupera" e o restante no "Green Care" ([00:02:45](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.7iinl7i2m0d3)).
  - **Impacto nas Equipes e Regras de Crédito** Ana Lucia apontou que a equipe de cobrança atende apenas clientes com dívidas em aberto, e a nova proposta de reestruturação para adimplentes desdobra-se em diversas complexidades, incluindo um aumento no volume e complexidade das regras, que se assemelham a regras de crédito ([00:05:59](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.wg6trd1gbek2)). Ela também ressaltou a importância de decidir quem será responsável por gerenciar essas regras, dado que as equipes atuais não têm isso em seu escopo ([00:07:14](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.ymnfemwwbsrb)).
  - **Validação do Escopo de Cobrança** Victor Barros Maciel esclareceu que o escopo de collections não se limita apenas a clientes inadimplentes, pois também há casos de "rescindidos" e "pulo parcela" para clientes adimplentes, o que não se encaixa na definição de cobrança tradicional ([00:08:26](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.gfh5ak3fhw5g)). Ana Lucia concordou que há um ponto importante sobre papéis e responsabilidades que precisa ser socializado com as partes interessadas para determinar quem é responsável pela execução e definição dessas operações ([00:09:39](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.sz0v3jubc9dq)).
  - **Proposta de Componente Centralizado para Reestruturação** Aurelio Saraiva apresentou uma proposta para um novo componente que centralizaria todas as reestruturações, independentemente do status de adimplência do cliente, para evitar a necessidade de sistemas separados ([00:12:11](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.7y5x09g3u9y3)). Ele sugeriu que esse componente utilizaria motores de decisão para gerenciar as regras de elegibilidade, delegando a criação de novas CCBs (Cédulas de Crédito Bancário) e as decisões de risco para as unidades de negócio (BUs) ([00:13:17](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.9acbwxsd6pen)) ([00:15:48](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.sjcz6p9ygt1d)).
  - **Dúvidas sobre a Capacidade das Unidades de Negócio** Pedro Correia questionou se as unidades de negócio estão preparadas para absorver a carga cognitiva de lidar com toda a estrutura de reestruturação de empréstimos, dada a grande divergência entre seus fluxos. Aurelio Saraiva argumentou que as BUs já lidam com a criação de novas CCBs em operações como o "topup" e que a análise de risco deve ser responsabilidade delas, não de Finops ou Collections ([00:18:10](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.z3cbpz5ekx7)).
  - **Revisão da Nomenclatura e Escopo** Cezar Gabriel Heinen Zaleski notou uma unificação de componentes e uma mudança na nomenclatura de "reestruturação de dívida" para "reestruturação de empréstimo". Ana Lucia explicou que essa mudança visa abranger um escopo mais amplo de alterações de contratos, incluindo clientes adimplentes, evitando a confusão de que "dívida" se refere apenas a inadimplência ([00:20:10](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.s3ebmbz64wo)) ([00:22:16](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.gka9osd2gpu4)).
  - **Propriedade do Novo Componente** Cezar Gabriel Heinen Zaleski expressou preocupação sobre a falta de um "dono" definido para o novo componente de pós-originação, pois a ausência de responsabilidade clara pode prejudicar o progresso. Aurelio Saraiva confirmou que ele estaria no escopo de pós-originação, mas que um responsável precisaria ser definido ([00:24:18](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.d6ypr24iuzgv)).
  - **Dinâmica das Regras e Absorção pela Nova Plataforma** Andrew Edberg levantou questões sobre a dinâmica das regras de renegociação, que mudam semanalmente, e como a nova plataforma absorveria essa orquestração complexa, sem perder a agilidade atual ([00:24:54](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.o4jarj10pk63)). Ele questionou quem tomaria decisões sobre a elegibilidade e as ofertas para os clientes, ressaltando a preocupação de que o novo sistema possa ser mais burocrático ([00:26:26](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.nabmo3zck2hq)).
  - **Progresso e Prioridades** Hudson Silva questionou o tempo estimado para a implementação da nova arquitetura e se as unidades de negócio estão priorizando esses ajustes ([00:29:58](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.tzcpn6r94y8s)). Aurelio Saraiva afirmou que não há estimativa de tempo e que a proposta é para o médio e longo prazo, sugerindo que as iniciativas atuais deveriam continuar, mas que as futuras deveriam se alinhar a essa nova direção ([00:31:09](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.6lf39cpjnqao)).
  - **Paralelismo de Iniciativas** Hudson Silva sugeriu que as equipes continuem desenvolvendo as iniciativas atuais em paralelo com a arquitetura mais complexa, para evitar a paralisação do trabalho já em andamento ([00:33:10](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.6bo8rbogbudw)). Ana Lucia concordou que a ideia não é parar as iniciativas, mas sim garantir que o desenvolvimento futuro se alinhe à visão de longo prazo, evitando retrabalhos ([00:34:21](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.6ce5xewuqz88)).
  - **Camadas de Regras e Descontos** Renato Zannon sugeriu que o novo componente se concentre na execução de modificações, aplicando regras de consistência, enquanto uma camada separada cuidaria das questões comerciais, como descontos e alçadas ([00:35:44](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.x6aair2qtsb2)). Ele enfatizou que essa separação ajudaria a pensar em regras mais basais e a evitar violações ([00:37:15](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.t6oax3dxyr1v)).
  - **Níveis de Regras e Tomada de Decisão** Ana Lucia concordou com a existência de dois níveis de regras: um para risco e tomada de decisão, e outro para questões como descontos, cuja localização ainda é incerta ([00:38:32](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.vfa3andyis6z)). Ela também expressou preocupação com o fato de algumas renegociações de taxa e extensão de prazo não estarem passando por um motor de validação de risco de crédito ([00:39:48](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.avso5e8acbrg)).
  - **Próximos Passos e Métricas** Gabriela Marques propôs organizar o tema, definir os próximos passos e atribuir responsabilidades para dar mais tração à iniciativa, que está atualmente “solta” ([00:41:24](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.mhadz53ofnya)). Ela também enfatizou a importância de a iniciativa nascer com métricas claras, como custo de crédito ou prevenção de inadimplência, para medir seu impacto ([00:45:14](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.68pm5kpcjt8s)).
  - **Fluxo de Aditivos** Ana Lucia questionou se o fluxo de aditivos que não alteram o valor do empréstimo e não são "topups" voltariam para a unidade de negócio, ao que Aurelio Saraiva confirmou que esses casos permaneceriam dentro da estrutura do novo componente ([00:46:29](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.l1lcp468rhs2)). Hudson Silva acrescentou que se o aditivo estiver intrinsicamente ligado à alteração de valor, deveria voltar para a BU ([00:48:55](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.eyn65t7f1yt9)).
  - **Preocupações com a Priorização de Collections** Valdeli Moscatelli expressou preocupação com a paralisação das iniciativas de collections, pois a equipe parou para reavaliar a arquitetura, e agora outras prioridades surgiram. Gabriela Marques sugeriu que a priorização seja discutida após a reunião com o Sérgio, após a equipe organizar o tema e definir o que está faltando ([00:50:42](https://docs.google.com/document/d/13Ec79MPi8-HhMfrwhlWOHJi7awIoDiiMTh3dpfASgxE/edit?ouid=108913238464406425154#heading=h.lq0glgpwj139)).

*Revise as anotações do Gemini para checar se estão corretas.*[ *Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Envie feedback sobre o uso do Gemini para criar notas*[ *breve pesquisa.*  
](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=Hl5l75IvwYkKIYaU8fgeDxIUOAIIigIgABgFCA)

# ð Transcrição  

 18 de jul. de 2025

## Reestruturações - Alinhamento ProdTech - Transcrição

### 00:00:00

   
**Ana Lucia:** e tal, basicamente o que a gente tem hoje em termos de renegociação é cobrança. Cobrança é cliente na implente, né? Eu não cobro um cliente que está adimplente, eu gero um fluxo de pagamento do cliente adimplente, cobrança é cliente inadimplente e as renegociações são para clientes inadimplentes. E aí quando a gente eh olha o o fato ali de que a gente deixa a gente fez um desenvolvimento flexível em Low e Collections, ainda tem uma fronteira aqui que para mim ela ela é bastante cinzenta na minha cabeça, tá? Eu vou falar assim, ó, na minha cabeça ela ainda bastante cinzenta. Eh, e um outro ponto é, hoje as regras dessas renegociações, elas são poucas e são bem chumbadas, né, pessoal? O Andre até tava me explicando um dia, eh, enfim, por exemplo, renegociação avançada, que é você deixar o cliente adiantar uma parte do pagamento que tá em aberto, né, da dívida mesmo do cliente ali, do que ele está devendo, sal do devedor cobrável dele e etc.  
   
 

### 00:01:25

   
**Ana Lucia:** É um negócio ali chumbado, 30%, pá, pá, p pá, não sei o quê, não sei o que lá. E para várias dessas renegociações, as regras são muito chumbadas. Então, junto dessa discussão toda nas renegociações, também tinha um ponto importante que era a gente aumentar o volume de regras e essas regras serem mais inteligentes, tá? E aí depois eu posso aqui compartilhar com vocês até um print que eu mandei até pra Gabi aí de uma agenda que a gente teve que tem um Miro, que a gente tem um exemplo dessas regras e elas, né, nesse momento começam a se desenhar infinitamente mais complexas. Então tem essa discussão, tem uma outra discussão que começou a rolar que é, a gente tá falando muito de renegociações, mas tem uma dor e uma oportunidade na acreditas. Quando a gente fala de reestruturação de empréstimo, demoramos um pouco para definir reestruturação do quê? É reestruturação da dívida, é reestruturação do contrato, é reestrutura. A nomenclatura final ficou reestruturação do empréstimo. Então, basicamente é eh depois que o cliente assina o contrato e a gente desembolsa, tudo que acontece posteriormente com esse contrato é uma reestruturação do empréstimo, entre aspas, tá?  
   
 

### 00:02:45

   
**Ana Lucia:** Entre aspas, é uma reestruturação do contrato, do contrato, não, é uma reestruturação do empréstimo, né? Isso pode gerar uma reestruturação de contrato, pode gerar um aditivo de contrato, pode gerar uma série de coisas, mas basicamente são alterações do empréstimo depois que ele já tá fechado, né? E aí a gente começou a se questionar, tá bom? Essa iniciativa de renegociação, eh, ela é uma parte importante, assim como a Val falou, então hoje o que tem de renegociação no ar também, qualquer coisa me corrijam. o que tem de renegociação, que não é sinônimo de reestruturação. Renegociação é um tipo de reestruturação, mas tem outros tipos de reestruturação de empréstimo. Mas o que a gente tem hoje ali falando de renegociação é para clientes inadimples. E quando a gente fala de ferramentas para operação, a gente tem a renegociação avançada que tá no recupera e o restante tá no green care, né? Então o time de cobrança, que é o time que cobra os inagins, ora tem que trabalhar no green care, ora tem que trabalhar no recuper. Essa é uma dor da demanda ainda de cobo de René. Mas a gente começou a discutir nesse ponto maior sobre falar eh da esteira de pós-originação como um todo, pensando na reestruturação dos empréstimos e a a gente entender se o que a gente tá desenvolvendo na iniciativa de combo de RENEG, ela tá em cima de uma arquitetura que vislumbra um futuro das reestruturações de empréstimo na Creditas como um todo, tá?  
   
 

### 00:04:24

   
**Ana Lucia:** E além das renegociações, portabilidade de vínculo é uma reestruturação de empréstimo. Eh, top é uma reestruturação de empréstimo que hoje a gente trata, entre aspas, como se fosse entre aspas, tá, gente? Como se fosse um fortil, né, em termos de esteira e tudo mais. Então, ao invés da gente ter um uma visão cíclica do contrato do cliente, hoje a gente trata o contrato como se fosse uma coisa que nasce, vai e morre e depois, né, se, por exemplo, se eu for fazer um popup, é como se eu tivesse começando tudo de novo. Então, muitas discussões sobre tá bom, qual que é a nossa linha mestre, o North Star, o o, né, o nosso mochot, etc. de arquitetura, quando a gente fala de ter opção de reestruturação de empréstimo para clientes adimplentes, que hoje a gente não tem é inadimplentes. Então, de fato, a gente ter um um áreas funcionais pro cliente, por exemplo, um cliente adimplente poder fazer uma ação de pular parcela. Isso não precisa ser uma coisa só para cliente na adimplant, né? Eh, e etc. E muitas discussões aí foram surgindo. Por quê? Quando a gente olha, por exemplo, o time de cobrança, o time de cobrança é um time que só atende e só atenderá clientes eh com dívida em eh com valor em aberto, né?  
   
 

### 00:05:59

   
**Ana Lucia:** Dívida com a gente, né? Eles não vão atender essa galera aqui que são os adimplentes, né? Falei com a Vívia, falei com o Víor e etc. E eles não vão. Então, e isso vai se desdobrando numa série de coisas. Outra, eu eu já vou deixar você falar, Vitor. Outra coisa é o volume de regras que começou a surgir e a complexidade. A gente começou a olhar, conversei com a Aurélio, conversei com o Zanon, conversei com a Miram, conversei com a André, conversei com a Vívia, eu conversei com um monte de gente e as regras que estão começando a se desenhar são basicamente regras de crédito, porque crédito no final do dia não é só o firstil, o contrato que tá entrando. Na hora que eu vou fazer uma reestruturação do empréstimo, eu tenho que de novo avaliar o risco dessa operação. E o risco não são só as regras de funding. As regras de funding, ela elas compõem parte das regras de risco. E aí assim um um ponto até que a gente conversou, né, no num dos nossos papos e etc aqui, que foi, gente, eh no final do dia eh essas regras elas vão crescendo. Isso não vai poder estar num sistema, dependendo do time de desenvolvimento.  
   
 

### 00:07:14

   
**Ana Lucia:** A gente vai fazer outro motor aqui, que quem que vai mexer nessas regras e etc. Então, eu senti que a gente já tava tomando algumas decisões, mas, por exemplo, o time do Vittor não vai mexer em regra, o time da Visa não vai mexer em regra, né? Não é o escopo deles e tal. Então, começou a sair uma série de discussões, muitos papos com muitas pessoas, até a gente chegar um pouco na visão que a gente tá descrevendo nesse documento que eu compartilhei com vocês, que a gente pode abrir aqui e repassar rapidamente. Ainda tá em nível de rascunho, tá? Não tá fechado, tá faltando bastante coisa. E aí a proposta de solução que o Aurélio conversando com o Passo, com o César, com o Andrew, etc. trouxe. E aí o que eu queria era socializar um pouco tanto o entendimento sobre o tema, se é comum aqui para todo mundo, se alguém tem algum ponto e também trazer um pouco aqui do desenho, trazer um pouco não, mas trazer o desenho que o Aurélio eh fez de to be, etc. E a gente exercitar algumas coisas, alguns cenários em cima desse desenho pra gente entender se isso é de fato para onde a gente aqui como grupo de trabalho entende que a gente deveria ir.  
   
 

### 00:08:26

   
**Ana Lucia:** Fala Vittor.  
**Victor Barros Maciel:** Eh, bom dia, pessoal. É, não, só queria reforçar, é porque quando a gente fala que collections trata só clientes ladimplentes em cobrança, em benefícios, isso não é uma realidade. A gente tem os recindidos que não necessariamente estão inadimplentes, mas a operação de cobrança oferece renegociações e e algumas soluções ali. Então, quando a gente sempre fala lá pra Isa, né, a só cliente na imples, ela vai levantar a mão ali e falar que não é muito bem uma realidade para benefícios. Então, só esse  
**Ana Lucia:** Угу.  
**Victor Barros Maciel:** esse ponto aqui. E também tem, por exemplo, no caso de pulo parcela, não necessariamente o cliente tá na implant, ele pode estar adimplente, mas é uma forma de renegociação ali para um mês que ele tá mais apertado e tal e para evitar uma futura inadimplência. Eh, tanto que acho que a gente até fazia ali, né, alguma ação de pula parcela eh via CX e era utilizado o Green Care ali como, eh, como operacionalização dessa dessa RENG. Então,  
**Ana Lucia:** Sim,  
**Victor Barros Maciel:** eh,  
**Ana Lucia:** mas esse é  
**Victor Barros Maciel:** quando  
**Ana Lucia:** um ponto importante, Vitor, CX.  
   
 

### 00:09:39

   
**Ana Lucia:** Tem um ponto importante aqui sobre papéis e  
**Victor Barros Maciel:** isso,  
**Ana Lucia:** responsabilidades que  
**Victor Barros Maciel:** Mas  
**Ana Lucia:** tava até trocando ideia com a Gabi, que em algum momento aqui a gente tem que também socializar um pouco com os stakeholders. Eu acho nessa visão da gente ter opções de reestruturação de empréstimo para clientes adimplantes e não adimplantes, quem são as áreas responsáveis pela execução e quem são as áreas responsável pela definição de como isso tem que funcionar? Acho que esse é um ponto que invariavelmente a gente tem que passar por ele, sabe? Yeah.  
**Victor Barros Maciel:** Sim. Eh, aí a ideia, pelo menos pelas conversas que a gente tava tendo ali com o Víor, era isso se tornar um alerviço, né? Caso, tipo, a parcela não seramente ser por para um consultor ali.  
**Ana Lucia:** Sim,  
**Victor Barros Maciel:** Mas é isso, só esse ponto aí especificamente de BNEF ali que eu queria reforçar. Yeah.  
**Ana Lucia:** boa. Até aqui tem alguém muito perdido ainda, não? Beleza. Auréliia, você consegue compartilhar com a gente a o desenho lá que você tinha proposto? E aí, Vittor? Eu compartilhei o material. Fica super à vontade lá de rabiscar na luz.  
   
 

### 00:10:55

   
**Ana Lucia:** Isso aqui não é assim, tá bom? Eh, eu queria que a gente fizesse a várias mãos esse material, tá? Eu eu só dei um start ali pra gente ter um ponto de partida. M.  
**Aurelio Saraiva:** Eh, todo mundo me escuta bem, né? Bom, acho que só só para um disclim aqui, tá? Eh, isso não tá batido no martelo ainda, tá? Esse desenho, tá? Então, a ideia é trazer para cá e a gente vê os pontos que a gente precisa. eh, e de entendimento a todo mundo, né, e fazer os ajustes que forem necessários aqui, tá? Eh, depois que a gente conversou aí com o pessoal, tá? Eh, César, Andrew e, opa, cadê aqui, eh, e o paz, né, que saiu de férias, né, o que acontece, né, a gente viu que muito da da do processo de reestruturação, tá, ele tava sendo muito atrelado ao componente de long restructor, né, e o componente de platform, tá? Eh, só que aí a gente entra nesse cenário que a comentou, né, essas fronteiras de collection que é inadiplente, né?  
   
 

### 00:12:11

   
**Aurelio Saraiva:** Eh, só que ao mesmo tempo, eh, como que eu vou fazer uma uma operação, né, via WhatsApp aqui, que o cliente ele pode iniciar  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** uma reestruturação automativa, seja inadiplente e seja adimplente, né? Aí se eu começar a separar isso eh no num contexto  
**Apresentação de Aurelio Saraiva:** Ora  
**Aurelio Saraiva:** de colé, né? Será que eu vou ter que ter dois WhatsApp, tipo um WhatsApp para cliente plant, quem que vai ficar responsável por cada fluxo? É meio difícil separar isso, né? Eh, e pro cliente e pro cliente final, né? Eh, para interfaz, né? Irrelevante, né? Então, a gente precisa de um fluxo aí, né? que a gente permita eh permita a reestruturação do empréstimo independente desses contextos que a gente tem aí com com essa área sinzenta, né? Então o que que a gente traz como um proposta aqui, né? Basicamente a ideia é a gente centralizar, né? Eh, a gente tá falando de uma de um componente novo aqui, tá?  
   
 

### 00:13:17

   
**Aurelio Saraiva:** Ele não tá nem dentro de collect, nem dentro de longis, né? Que ele é o ser o componente responsável. unicamente por fazer toda parte de reestruturação, seja ela de top, troca de dívida, troca de de vencimento, pô parcela, não importa o que vai precisar, né? Eh, a gente trouxe aqui também eh alguns elementos a mais a aqui de componentes de plataformas, que é a estrutura de decision, que a ideia é que a gente use ali as nossas ferramentas de motores, né, para ajudar a tomar decisão. Ou seja, né, a ideia é que a gente essas regras que falou que estão crescendo para várias sobre elegibitar, se pode ou não pode, eh cliente que pagaram três parcelas, metade do contrato, se tá inadiplente, né, a gente comece a delegar isso para pra estrutura de decisão, né, onde eu tenho uma área que centraliza esse processo e basicamente a gente consegue eh tomar essa decisão aqui dentro desse desse serviço aqui. aqui, tá? Eh, só que ele não consegue resolver tudo, tá? Então, basicamente, aí quando chega nesse serviço aqui, a gente vai meio que esse serviço ele vai ficar responsável em fazer duas dois tipos de bifurcação, tá?  
   
 

### 00:14:42

   
**Aurelio Saraiva:** A gente tem dois tipos de de reestruturação. Uma que a gente tem uma nova CCB, tá? Que a gente tem uma nova CCB aqui e o outro fluxo que a gente não tem uma CCB, tá? Quando a gente não tem uma CCB, a gente geralmente vai lá, faz alteração diretamente em long, né, reflete no fundo e a a vida segue. Por quê? Porque não houve modificação do saldo devedor, né? E o contrato da pessoa é exatamente o mesmo, tá? Salvo algumas mudanças no plano de parcela que foi alterado, tá? Porém, também tem um outro cenário que é eh eu preciso de uma nova CCB ou eh alguma situação que eu preciso dar baixa no contrato anterior ou e criar um novo contrato. É nessa parte aqui é que a gente resolveu trazer como uma proposta para que Finópolis e Colé não tivesse regras, né, sobre a esteira, sabe? Porque assim, quem que pode liberar uma nova CCB? Abu, ela  
**Ana Lucia:** Só  
**Aurelio Saraiva:** é  
**Ana Lucia:** que  
**Aurelio Saraiva:** responsável  
**Ana Lucia:** é é  
**Aurelio Saraiva:** por isso.  
   
 

### 00:15:48

   
**Ana Lucia:** é top, né, Aurélio?  
**Aurelio Saraiva:** Isso. Top, Sopap, né? Quem pode criar uma nova CCP, no caso do Topk, né? É a é a BU, sabe? É ela que vai tomar uma decisão de crédito, né? Eh, de risco. É ela que vai analisar se eh talvez eu precise de uma biometria, se talvez eu precise de um documento adicional do cliente, se eu preciso coletar dados adicionais. é a BU que vai tomar essa decisão, né? Então, a ideia é que a gente faça eh delegue esses esse fluxo aqui, né, paraas esteiras de de produto mesmo, tá? Então, assim, a gente deve levar isso lá paraa esteira, né? Eh, e quando esses contratos teoricamente são assinados, né, lá via BSP, o onboard ocorre, né, e isso é refletido automaticamente. Isso acontece hoje, eh, naturalmente, tá, quando ocorre top ali, né, a gente já tem baixa do contrato anterior, já tem o onard do contrato novo. Eh, e aí, basicamente, a gente estaria delegando isso tudo para pra esquerda, tá?  
   
 

### 00:16:57

   
**Aurelio Saraiva:** Pode falar aí.  
**Victor Barros Maciel:** Eu  
**Aurelio Saraiva:** Fala aí, perdão.  
**Pedro Correia:** Eu  
**Victor Barros Maciel:** coloquei  
**Pedro Correia:** vou te mandar  
**Victor Barros Maciel:** aqui no  
**Pedro Correia:** uma mensagem aqui.  
**Victor Barros Maciel:** É,  
**Gabriela Marques:** Ô  
**Victor Barros Maciel:** desculpa,  
**Gabriela Marques:** V,  
**Victor Barros Maciel:** Pedro. Eu eu coloquei aqui no  
**Gabriela Marques:** eu acho que não tá,  
**Victor Barros Maciel:** Não,  
**Gabriela Marques:** porque aí  
**Victor Barros Maciel:** tá?  
**Gabriela Marques:** não muda  
**Victor Barros Maciel:** Eu  
**Gabriela Marques:** nada.  
**Victor Barros Maciel:** eu tinha perguntado aqui Auréliia no chat se portabilidade de vínculo entraria aqui nesse Sì.  
**Ana Lucia:** Portabilidade de vínculo é uma reestruturação de empréstimo, então teria sim alguma alteração aqui. Na verdade, reestruturação  
**Aurelio Saraiva:** S  
**Ana Lucia:** de empréstimo é toda a alteração que a gente faça no contrato do cliente. Isso é uma reestruturação de empréstimo, seja  
**Renato Zannon:** Tut  
**Ana Lucia:** com anuência do cliente, tipo, tem que gerar um aditivo para ele assinar, etc. ou não, né?  
**Aurelio Saraiva:** aí a gente tem os fluxos aqui, né? Vai para benefício, né? benefício, se tiver detalhes de operações que só benefício consegue executar, né, vai prest benefício e lá os motores de benefício executam o processo, né, e devolve isso de forma pronta já para só para long, né, executar a alteração que precisa ser feita.  
   
 

### 00:18:10

   
**Pedro Correia:** Aurélio, minha pergunta vai ser um pouco mais, não sei, mais, não sei se vai ser complexo aqui, tá? Mas assim, eh, a gente estaria levando toda essa carga cognitiva para cada uma da das unidades de negócio e em teoria elas não estão preparadas para lidar com toda essa essa estrutura atual. É muito divergente cada um dos dos produtos aqui. Eh, faz sentido a gente tirar tudo isso dentro de uma de um único local de renegociação e levar isso para dentro de cada uma das unidades de negócio, sabendo que elas têm uma divergência  
**Renato Zannon:** Ora  
**Pedro Correia:** muito grande entre os seus fluxos.  
**Aurelio Saraiva:** Eh, na verdade ela já faz isso, né? Ela já tem um fluxo, já é parte do da da skill da unidade de negócio, por exemplo, de auto fazer um topup. Ele já sabem fazer isso, sabe?  
**Pedro Correia:** de  
**Aurelio Saraiva:** Eh,  
**Pedro Correia:** uma forma simplificada, né?  
**Aurelio Saraiva:** não, mas é aqui que tá o ponto é eh quando eu tô mandando para nova paraa esteira, tá? A gente tá mandando para criação de uma nova CCB, é o que eles já fazem, sabe? O que acontece é se eu tenho quitação de um contrato anterior, né?  
   
 

### 00:19:18

   
**Aurelio Saraiva:** O que que eu vendo? O que que vende o contrato anterior para para eu fazer um novo contrato? Um saldo devedor. A única coisa que eu tenho é como se eu fosse um IQ com que a BU tivesse lidando com o IQ, sabe? ela vai fazer uma aprovação, ela tem um um IQ, ela tem uma margem que ela pode aprovar e ela tem uma margem comprometida e eu vou seguir o fluxo como se fosse um IQ normalmente e aí é pode ter desimbolso ou pode não ter desimbolso, entendeu? Então assim, teoricamente já é o fluxo que a BU já já entende, né? Não, a gente não tá inquerendo nada de novo no na estrutura deles.  
**Pedro Correia:** É, não, eu penso muito mais no sentido da gente precisar pular alguma algumas etapas que em teoria já já existem de  
**Aurelio Saraiva:** É responsabilidade  
**Pedro Correia:** fal de biometria  
**Aurelio Saraiva:** da BO nesse  
**Pedro Correia:** e tudo  
**Aurelio Saraiva:** caso.  
**Pedro Correia:** mais.  
**Aurelio Saraiva:** É responsabilidade da BO fazer isso, né? Ela que deveria julgar se ela deveria pôr uma etapa ou não, né? Não Finopis ou Collection, né?  
   
 

### 00:20:10

   
**Aurelio Saraiva:** Não é eles que têm que dizer: "Olha, eu não vou pedir biomepria ou não vou pedir documentoscopia". Por quê? Porque é uma operação de risco. Quem que toma esse risco? é a unidade de negócio, né? Então assim, a gente delega para unidade de negócio e aí ela ela deveria analisar, por exemplo, se ela deveria ou não pular alguma etapa do fluxo, né?  
**Cezar Gabriel Heinen Zaleski:** Ô Aurélio, eu fiquei só curiosidade, né? Porque como eu participei do início dos desenhos ali onde tava restauração de empréstimo, né? No início você tinha colocado restauração de dívida e tinha um componente de collections platform ali. Pelo que eu vi eles se unificaram ali, enfim, voltou a ser colet platform, só que o nome, né? Me parece, né? Não sei se  
**Aurelio Saraiva:** É  
**Cezar Gabriel Heinen Zaleski:** foi isso.  
**Aurelio Saraiva:** o ponto, o ponto não tinha mais um componente aqui, né? Na verdade, esse daqui que você tinha, né?  
   
 

### 00:21:03

   
**Cezar Gabriel Heinen Zaleski:** Isso. Aham.  
**Aurelio Saraiva:** eh, que era mais antigo, só que a gente retirou esse componente aqui do processo, eh, principalmente para se comunicar com os canais aqui, tá? Porque assim, ele é aquele ponto que a gente comentou no começo ali dai, né? Eh, collection hoje tá tá responsável por clientes inadiplent, né? Como é que eu vou criar um fluxo aqui de WhatsApp, mobile e Ura, eh, para lidar com público que ele tá mais amplo do que o Scopo de Collection, ou seja, eh, eu posso iniciar um processo aqui que não necessariamente é um cliente na DM Plant, sabe? Eu posso iniciar um top, né? E aí, como que isso se reflete dentro do escopo de collection? ficar eh orquestrando um fluxo que não é do escopo dela. Então, eh vamos tirar esse negócio para fora, né? Por causa que aí a gente abraça mais eh um contexto um pouco mais genérico aí, né? Ou seja, eu preciso fazer uma reestruturação, né? Eh, do empréstimo, independente se tá adiente ou inadimplente  
   
 

### 00:22:16

   
**Ana Lucia:** Inclusive Topap, acho que esse é um ponto que quebra bastante,  
**Aurelio Saraiva:** total.  
**Ana Lucia:** né, César? Porque eh não é nenhum tipo de negociação do jeito que hoje a gente faz. E a mudança de dívida, explicando para todo mundo eh do ponto de vista de business, as áreas de negócio. Entendimento de business é que dívida está atrelado ao cliente estar devendo pra gente. É, é cliente com eh parcela não paga. Isso é dívida. Então, se a gente chama de, como é que era o nome que tava? e reestruturação  
**Aurelio Saraiva:** Respiração  
**Ana Lucia:** de  
**Aurelio Saraiva:** de dívida,  
**Ana Lucia:** dívida.  
**Aurelio Saraiva:** né?  
**Ana Lucia:** É a  
**Aurelio Saraiva:** Ok.  
**Ana Lucia:** na visão de business a gente tá restringindo a clientes que t parcelas em aberto com acreditas e não pagaram. Por isso que a gente mudou o nome para reestruturação de empréstimo. Na verdade, essa foi uma discussão acalorada que rolou numa reunião. A gente começou com reestruturação só e aí reestruturação só tava dando muita discussão por quê? eh remet a reestruturação de contrato. E aí quando a gente fala de aditivo, tava gerando confusão.  
   
 

### 00:23:29

   
**Ana Lucia:** Ah, então tudo que a gente tá fazendo, a gente tá falando só de reestruturação de contrato, ou seja, mexer naquela CCB que já existe e tal. Não, aditivo a gente também tá colocando nesse scopo. Ah, então vamos chamar de reestruturação de dívida, né? Só que aí reestruturação de dívida para negócio, para business, quer dizer eh, cliente na implante. Aí mudamos uma terceira vez para reestruturação de empréstimo, porque aí a gente abrange o escopo mais amplo. Foi essa a motivação, tá, galera?  
**Aurelio Saraiva:** É  
**Cezar Gabriel Heinen Zaleski:** Ah,  
**Aurelio Saraiva:** isso.  
**Cezar Gabriel Heinen Zaleski:** entendi.  
**Aurelio Saraiva:** Rolou tudo isso aí desde da do papo de segunda. Muita coisa rolou.  
**Cezar Gabriel Heinen Zaleski:** muita coisa. Mas aí só a curiosidade, né? Pensando que vocês colocaram que o escopo de collect ali é cobrança, né? Algo em nadimplente, mas esse cara ele tá na zona cinzenta ali, né? Então ele ainda teria no escopo ali collection ou que que vocês têm  
   
 

### 00:24:18

   
**Aurelio Saraiva:** Eh,  
**Cezar Gabriel Heinen Zaleski:** pensado  
**Aurelio Saraiva:** ele  
**Cezar Gabriel Heinen Zaleski:** para esse  
**Aurelio Saraiva:** estaria,  
**Cezar Gabriel Heinen Zaleski:** cara?  
**Aurelio Saraiva:** ele estaria no escopo que é pós originação, tá?  
**Cezar Gabriel Heinen Zaleski:** Tá?  
**Aurelio Saraiva:** assim, eh, eu escre originação  
**Ana Lucia:** A  
**Aurelio Saraiva:** independente  
**Ana Lucia:** gente vai jogar  
**Aurelio Saraiva:** independente  
**Ana Lucia:** a moeda  
**Aurelio Saraiva:** se  
**Ana Lucia:** pro  
**Aurelio Saraiva:** é  
**Ana Lucia:** alto.  
**Aurelio Saraiva:** independente se é collection of nots, assim, eh, porque isso, eh, inclusive pode mudar, né, assim, daqui a se meses a gente pode vir e falar, beleza, não é mais collect, vamos criar uma outra área, né, e a gente vai lá e cria outra área ou que abrace tudo, por exemplo. Então, assim, é um componente depois originação, né?  
**Cezar Gabriel Heinen Zaleski:** Uhum. É, o ponto é só cuidado, né? Porque quando não tem um dono definido é ruim, né? Só só  
**Aurelio Saraiva:** É,  
   
 

### 00:24:54

   
**Cezar Gabriel Heinen Zaleski:** esse é meu  
**Aurelio Saraiva:** alguém  
**Cezar Gabriel Heinen Zaleski:** ponto,  
**Aurelio Saraiva:** vai,  
**Cezar Gabriel Heinen Zaleski:** né?  
**Aurelio Saraiva:** é, não, alguém  
**Ana Lucia:** É.  
**Aurelio Saraiva:** vai ter que ter um dono aí dentro do de pós ordinação.  
**Cezar Gabriel Heinen Zaleski:** Mhm.  
**Andrew Edberg:** A minha dúvida, ela vai de encontro com o que o César acabou de falar aí, vai falar um pouco disso, né? por exemplo, quando você tira ali e deixa algo mais genérico, por exemplo, que a ideia foi atender principalmente ali os clientes adimplentes. Acho que ficou claro, mas eh quando a gente fala do CP, né, e principalmente aqui de alguns outros de algumas outras eh regras que a gente possui aqui em relação ao cliente, é muito dinâmico. Eh, então, por exemplo, hoje a gente tem algumas definições de que eh para determinados clientes, como determinada faixa de atraso, ele só pode, por exemplo, eh, ter uma data de vencimento ou D z0 ou D mais 3, por exemplo. Hoje isso é controlado por isso é variável, isso muda toda semana. Então o meu ponto é se definições estabelecidas basead em perfis determinado fas de atras o quão dinâmico vai ser essa questão quando isso for operacionalizado porque a gente vai ter a complexidade das regras sim o ecossistema de promessas também que carrega muitas responsabilidades aqui, né, principalmente em relação aos canais.  
   
 

### 00:26:26

   
**Andrew Edberg:** Eh, aí a dúvida que também não é só, eu sei que a gente tá falando muito de reestruturações aqui e tal, mas pelo que eu tô entendendo, esse essa nova plataforma ela visa absorver toda essa orquestração, mas o o que ela vai absorver de fato, né, em relação à pós-originação, porque do jeito que tá desenhado vai absorver tudo, né? eh onde que vai onde que ficarão as outras composições das outras regras que dentro do circuito inteiro aí de reestruturações e tal também fazem parte dessa, né, dessa  
**Aurelio Saraiva:** É, eu  
**Ana Lucia:** negativação,  
**Aurelio Saraiva:** acho, é,  
**Ana Lucia:** por  
**Andrew Edberg:** desse  
**Ana Lucia:** exemplo,  
**Aurelio Saraiva:** eu acho  
**Andrew Edberg:** dia  
**Aurelio Saraiva:** que  
**Andrew Edberg:** a dia,  
**Aurelio Saraiva:** vale.  
**Ana Lucia:** não entra aqui, viu?  
**Andrew Edberg:** não, mas não negativação, falo as outras regrinhas ali. Então, por exemplo, nem todo cliente está apto a, por exemplo, a a fazer uma uma negociação pelo WhatsApp, por exemplo, quem vai tomar essa decisão? Quem vai tomar a decisão de que a gente vai oferecer pro cliente que acessar o aplicativo uma uma renegociação X com X% de desconto? É onde que isso vai est configurado?  
   
 

### 00:27:44

   
**Andrew Edberg:** quem vai tomar essa decisão? Vai ser o componente ou vai ser decision? Então, acho que eh um pouco que é um pouco do nosso dia a dia hoje, né? Assim, as coisas acontecem. Então, eh dependendo do do run rate, que ele é semanal, né? você vai ter ali uma estratégia específica para um determinado grupo de faixa de atraso que está com menos eficiência de recuperação. Então você oferece ali uma tabela Serasa, por exemplo, que vai oferecer eh eu te ofereço aqui um uma RENEG avançada com X% de desconto se você fizer hoje. E essa campanha sai, por exemplo, sai hoje convencimento para terça-feira. A a a minha preocupação é essa dinâmica, ela precisa ser muito bem desenhada, porque hoje isso é muito muito bem, né? Vou colocar assim, mas é bem orquestrado de certa maneira, do jeito que é hoje. Então a preocupação é em algum momento, que é um pouco do que o Pedro falou, né? Como que isso vai sendo absorvido ali paraas bi, né? de maneira geral, assim, porque parece que a gente tá criando algo bem fechado e um pouco mais e um pouquinho mais burocrático do que é hoje. E me parece que talvez a gente perca um pouco de dinâmica nessa nessa questão da nossa recuperação de crédito hoje, o modo como a gente trabalha.  
   
 

### 00:29:13

   
**Aurelio Saraiva:** É.  
**Andrew Edberg:** Eu  
**Aurelio Saraiva:** Uhum.  
**Andrew Edberg:** fiquei com essa  
**Aurelio Saraiva:** É, eu  
**Andrew Edberg:** dúvida  
**Aurelio Saraiva:** não, eu  
**Andrew Edberg:** assim  
**Aurelio Saraiva:** não sei,  
**Andrew Edberg:** do modo  
**Aurelio Saraiva:** eu  
**Andrew Edberg:** como  
**Aurelio Saraiva:** não sei,  
**Andrew Edberg:** foi  
**Aurelio Saraiva:** não  
**Andrew Edberg:** explicado.  
**Aurelio Saraiva:** sei se responder, tá? Tá, tirei que ver no dia a dia, tá? Mas assim, eh, não significa que isso aqui é uma única aplicação, tá? E ela é um monolit da vida. Um contexto de reestruturação de dicas, né? Se a gente precisa de outras estruturas, a gente que vai criar eh ao redor aqui se se precisar, tá? Eh, quanto a BU ali, né? Entender essas regras aí, né? Eu acho que a BU ela não tem que entender, tá? Ela para ela é um contrato com uma dívida eh atrelada ao IQ, né, ao topo da vida, né? Então assim, se quem tá decidindo aqui a legibilidade se pode ou não pode seguir com aquela andamento, né, tá aqui na decision, né, né?  
   
 

### 00:29:58

   
**Aurelio Saraiva:** Eh, como a gente vai organizar isso aí para manter essa dinamicidade hoje, né? Eh, não sei o que falar, tá? A gente tem que avançar um pouquinho ainda, tá? Mas assim, eh, a gente não tá falando que é um existe para amanhã também, tá? Então, assim, tem muita coisa que tem que fazer, tem que ser discutida, né? E e entendida ainda, né?  
**Andrew Edberg:** О.  
**Aurelio Saraiva:** na frente  
**Hudson Silva:** Boa. Posso passou? Eu queria fazer uma pergunta aqui. Eh, cara, é, eh, diante do cenário que a gente já tem hoje, assim, eh com as genas funcionando no modelo que elas estão já, eh, e a gente subiria em produção ali o combo, eh, em breve, assim, como estivesse sem, sem essa arquitetura toda. Eh, eu queria saber eh como que em quanto tempo mais ou menos a gente conseguiria botar isso aqui de peça, se isso já foi estimado. Eh, e se eu entendo que depende muito de BU também fazer fazer esses ajustes e se isso é priorizado assim, porque a cada dia que passa, eu entendo que o combo ele entregaria muito mais valor se tivesse em produção hoje, assim, né?  
   
 

### 00:31:09

   
**Hudson Silva:** Eu entendo que com esse fluxo aqui ele se torna mais complexo em questão de desenvolvimento, só para saber se tem, sei lá, um uma estimativa de desenvolvimento e comprometimento das Bus ali para pro desenvolvimento disso, pr gente colocar o quanto antes em produção. Угу.  
**Aurelio Saraiva:** Não, não tem, não tem estimativa. A gente tem que aprofundar ainda mais no detalhe, né? Tem que ter mais discussão. Eh, assim, isso aqui não é não é o que a gente precisa executar amanhã, tá? Eh, isso aqui é é uma ideia do que a gente tá olhando pro médio longo prazo, tá?  
**Pedro Correia:** Mas,  
**Aurelio Saraiva:** Então assim,  
**Pedro Correia:** mas  
**Aurelio Saraiva:** se tem  
**Pedro Correia:** Aurélio,  
**Aurelio Saraiva:** alguma coisa  
**Pedro Correia:** esse  
**Aurelio Saraiva:** de  
**Pedro Correia:** é o ponto  
**Aurelio Saraiva:** andamento  
**Pedro Correia:** importante. Eu gostei dessa provocação do Woodson, porque eu acho que ele é bem bem relevante, porque assim, ó, será que faz sentido eles pararem a as iniciativas que eles estão fazendo ou até as atividades que eles estão contemplando, sabendo que a gente vai ter isso no futuro ou faz sentido eles continuarem fazendo de forma com que eles possam começar a se adaptar nesse tipo de arquitetura?  
   
 

### 00:32:07

   
**Pedro Correia:** Eu acho que é uma decisão bem relevante que que vale a gente explorar.  
**Aurelio Saraiva:** acho que assim, eh, É assim, não é para acho que pra gente parar tudo que a gente tá fazendo, né? Aí eu depende da daí, né? Mas eh, mas assim, não é parar todo mundo que tá fazendo, tá? Ou seja, a gente tem uma visão aqui que é de de onde a gente quer chegar de médio longo prazo, tem que quebrar ela em várias fases anteriores, né? Eh, eh, e tentando eh seguir nesse caminho, tá? assim, se já tem alguma coisa rodando hoje, eu entendo que mantém, sabe? Se tem uma estratégia hoje seme executada nesse momento, eu entendo que mantém, né? A gente precisa agora ajustar o curso da das próximas iniciativas relacionadas a isso, né? Para caminhar nessa direção aqui, né? Quanto ao comprometimento de BU ali assim, né? Para eh sim, as BU elas precisam se comprometer, né? Elas precisam começar a estruturar algumas outras coisas. Quem tá preparado hoje, benefícios, né? e auto fim em parte que tá preparado para para receber essa estrutura, né?  
   
 

### 00:33:10

   
**Aurelio Saraiva:** Eh, até porque elas precisam também se conectar ao BSP contract, né? Pra gente poder fazer o onboard automático e tudo mais, né? Então assim, precisa desenvolvimento da BU, ela precisa se estruturar, mas isso eu acho que aí é é um trabalho de média, um prazo aí, né? E aí tem um comprometimento com o monográfico que vai rolar, que que a gente vai levar eh vai levar essa necessidade aí também, né?  
**Hudson Silva:** Boa. É,  
**Ana Lucia:** Eh,  
**Hudson Silva:** essa minha provocação, desculpa, era mais para ter esse sentido, porque a iniciativa, ao que eu entendo do lado de collection aí, ô Víor, se tiver falando uma bobrinha que você me corrige, tá pausada, né? E aí a gente aqui em Lowan desenvolveu o caring vetor, porque de nada a gente agrega valor se a gente não tiver um front lá ou um parte que consegue operacionalizar isso pro time lá de negociação, né? Então, sei lá, se a gente pudesse, sei lá, pelo menos fazer paralelamente, a gente bota em produção, faz algum processo que a gente consiga e tocando esse processo e dar vazão paraa iniciativa que a gente já desenvolveu e estamos desenvolvendo,  
**Apresentação de Aurelio Saraiva:** Tur  
**Hudson Silva:** cara, e ao mesmo ao mesmo tempo desenvolver essa arquitetura mais complexa, sem ter que parar toda a iniciativa e todo o processo que a gente tava tocando já, sabe?  
   
 

### 00:34:21

   
**Hudson Silva:** Acho que foi foi mais esquisito aqui a minha  
**Aurelio Saraiva:** Entendi.  
**Hudson Silva:** a minhação, mas eu  
**Ana Lucia:** A  
**Hudson Silva:** entend  
**Ana Lucia:** ideia não é parar as iniciativas, tá gente? A gente já falou sobre isso. A gente até falou assim: "Vamos só dar um passinho para trás". Eh, vamos desenhar o nosso futuro ideal onde a gente quer chegar pra gente garantir que as coisas que a gente começa a desenvolver, por mais que elas ainda não partam já para essa solução ideal, elas sejam desenvolvidas de forma que elas vão caminhando para para essa solução e não que eu desenvolvo uma coisa que depois eu não consigo encaixar nesse desenho, entendeu? Eh, desde o começo a gente falou, a gente não vai parar dois anos, porque eu chuto uns dois anos assim, você sabe, para as be se adaptarem e n para depois a gente começar a agregar valor, não é isso. A ideia é só a gente desfazer um pouco aquele caminho da gente pensar só no agora e lá na frente a gente vê o que faz. Então, é uma desconstrução no sentido de  
**Aurelio Saraiva:** M.  
**Ana Lucia:** onde é que a gente quer chegar no futuro e depois eu quebro e não começar já quebrando, né? Porque depois se eu começo com a visão já quebradinha, eh, lá na frente é aquele negócio de, ah, vamos refazer, refaz, refaz, refaz, refaz, refaz, refaz.  
   
 

### 00:35:44

   
**Ana Lucia:** e um a um certo nível de refazer e de adaptação. Isso é normal do desenvolvimento incremental, mas toda hora, ah, vamos jogar fora e fazer outro, jogar fora e fazer outro, porque a gente não parou em algum momento e falou para onde é que a gente precisava ir. Isso é o desperdício, entendeu? Então, em nenhum momento, a ideia é parar tudo e não vamos fazer enquanto não for esse o desenho final da solução. Mas a ideia é  
**Renato Zannon:** Eu  
**Ana Lucia:** tudo que a gente começar a desenvolver a partir de agora, ir caminhando para se ir se encaixando ao longo do tempo nessa solução ou numa evolução dessa solução aqui, que nem Aurélio falou, isso aqui é uma proposta, né? A gente ainda precisa discutir, evoluir alguns pontos.  
**Aurelio Saraiva:** Зано  
**Renato Zannon:** eu perdi um pouco o time do meu comentário, na verdade, mas era sobre o ponto do Andrew, eh sobre os descontos, a questão mais comercial e como isso encaixa aqui. Eh, falando da da pessoa que entrou no bonde agora e que senta na janelinha, tá? Mas dando uma visão aqui, eh, eu enxergo que esse novo componente ele se encaixa eh principalmente se a gente imaginar ele como uma forma de executar a modificação em si. então, que coloca regras de consistência, eh, que não permitam algo inválido ou algo, sei lá, que que a gente não consiga, eh, ceder, por exemplo, depois.  
   
 

### 00:37:15

   
**Renato Zannon:** Então, algo bem mais eh daqui não passa. E a gente teria que ter uma outra camada que pensa do lado mais comercial a nível de descontos e alçadas e quanto a gente deveria ou não deveria dar pro cliente. Eh, mas é um jeito que eh eu enxergo que a gente tem que ter, talvez estruturar melhor essa visão de eh qual que é essa margem que a gente quer dar e e quer ter de flexibilidade para dar esse desconto para não ficar um negócio muito adop. Eu acho, eu, pelo menos das conversas que a gente teve e tal, me parece que é um negócio bem caso a caso, que a gente tem margem para pensar um pouco melhor até onde isso vai. E aí ter duas camadas diferentes que pensam nesses desses dois escopos, acho que vai ajudar nisso. Um do cara daqui não passa isso aqui é o máximo possível e o outro cara no WhatsApp eu mudar uma campanha XPT que vai oferecer tanto. Eh, então acho que é e assim o fato de ser um componente mais agnóstico e que é compartilhado eh entre Finops e Collections ajuda nisso, sabe? que ajuda forçar a gente a pensar em regras mais basais e que não podem ser violadas em nenhum dos casos.  
**Apresentação de Aurelio Saraiva:** Tut  
**Ana Lucia:** Eh, eu sei que tem mãozinhas levantadas.  
   
 

### 00:38:32

   
**Ana Lucia:** Posso só pegar esse gancho do Zanão rapidinho? Eh, tem coisas que é tipo, é é risco que a gente não quer correr e e na decision é é muita questão sobre risco. Então, executar lá o collections, como é que é o nome lá do do modelo de DS que o pessoal criou?  
**Cezar Gabriel Heinen Zaleski:** col  
**Andrew Edberg:** Beij  
**Cezar Gabriel Heinen Zaleski:** score, não  
**Ana Lucia:** É.  
**Cezar Gabriel Heinen Zaleski:** é?  
**Andrew Edberg:** col.  
**Ana Lucia:** E e sabe aquelas eh eu ainda tô com essa dificuldade eh também, não sei se vocês, mas eu vejo claramente que a gente tem dois níveis de regras. No único exemplo que a gente tem, que é da renegociação, na minha cabeça a gente só tem um exemplo de como é que as coisas vão ficar, que é renegociação avançada. E é um exemplo. Então tem um outro ponto de para mim que é assim, ah, paramos o negócio lá que dá entrega de combo de reneg. Para mim não é que parou. A gente não terminou de definir com negócio. A gente tem um esboço das regras e a definição não tá pronta. A gente começou, eu acho que a gente começou a iniciativa de trás para frente. Negócio ainda nem sabia direito o que quer, a gente já tava desenvolvendo.  
   
 

### 00:39:48

   
**Ana Lucia:** Então a gente ainda precisa terminar de fechar as regras com a área de negócio. A gente tem um esboço com eles sobre renegociação avançada de como é que vai ser. Olhando para aquele esboço, tem dois níveis de regras, de fato. Um que é tomada de decisão de risco, que me parece ali, e um outro nível que acho que é um pouco desse que vocês estão falando, que a gente precisa entender de fato onde é que ficaria. Tem um outro ponto que eu comecei a pensar e até dei um um susto de leve na cadeira, por exemplo, que é tipo as renegociações de taxa e extensão de prazo hoje não estarem passando por um motor onde crédito tá validando o risco dessa operação. A gente tá rodando as regras do fundo, OK, mas não é só regra de fundo. a gente tem que avaliar o risco daquela operação de reestruturação para validar que a operação vai poder alterar aquela taxa dentro de um range que faça sentido. Não pode ser qualquer coisa desde que esteja dentro do fundo. Extensão de prazo também, né? Então eu também acho, tem regras que vão ficar na decisão indine na minha cabeça, mas tem uma outra aí que é uma incógnita. A gente precisa pensar.  
**Gabriela Marques:** Eh, o nosso tempo já tá quase acabando aqui, mas indo na linha da provocação do UD, que eu também gosto bastante, eu acho que assim, é a gente pensar como que a gente consegue dar mais tração pro tema pensando no curto, médio e no longo prazo, né, obviamente.  
   
 

### 00:41:24

   
**Gabriela Marques:** o que que a gente já fez até hoje e e como que o que foi feito até hoje se conecta com a nossa visão de futuro, que é onde a gente quer chegar, e aí a gente começar a definir próximos passos e quem vai fazer o quê, porque hoje, por mais que o tema ele não esteja parado, mas ele também não tá andando na velocidade que a gente gostaria, tá? Uma coisa que tá meio no solta, né? Tipo, o que que tá faltando? A definição das regras? Tá faltando alguma coisa no código? tá faltando algum tipo de discovery, então acho que a gente tem que organizar o que que tá faltando hoje. E aí na aí não sei na Lu, nessa reunião de sexta-feira com o Sérgio, eu não sei se vale a pena mostrar como é hoje, aonde a gente quer chegar e o que a gente tá fazendo para chegar lá. Não sei, não sei se seria algo mais ou menos nessa, nessa linha. E aí, se for algo nessa linha, eu acho que ajuda a gente até  
**Aurelio Saraiva:** ද  
**Gabriela Marques:** organizar o que que a gente tem que fazer para chegar lá, sabe? Tipo, com o que já tá pronto hoje. Então é como que funciona a nossa arquitetura, nossa visão de futuro, que é um pouco do que o o que o Aurélio mostrou aqui, e qual que vai ser o nosso caminho para chegar nessa  
   
 

### 00:42:36

   
**Aurelio Saraiva:** M.  
**Gabriela Marques:** nessa visão de futuro, né? o que o time já fez, o que que tá faltando. Aí a gente vem com toda a parte de regras de negócio e tudo mais e ver se a gente consegue dar a Ah, boa. E ver se a gente consegue dar uma atração nisso, tipo até sexta-feira mesmo, né? Que como a reunião é sexta-feira, a gente precisa minimamente estar com tudo isso eh definido até até sexta. Então assim, pensando em próximos passos aqui, eu acho que seria algo nessa linha. M.  
**Victor Barros Maciel:** Bom, eh, sobre as regras, né, a gente, eh, até começou ali, eh, com a conversar com com o Víor, com a Vívia, eh, aí mais focado portfólio alto, né, essas regras a gente já tava, apesar de ter sido um esboço ali, né, a gente já teria até condições de de começar a executar ali a as que foram definidas. Eu acho que a gente não vai ter regra de negócio todas definidas 100% de início. Acho que era justamente a gente ia começar para ver se realmente era o caminho que a gente iria executar, né? A gente de fato, se a gente tá esperando ter regras de negócio de todas as renegs de auto home benefícios para começar, a gente nunca vai começar porque acho que n nem eles sabem ainda como Anu falou, né?  
   
 

### 00:44:06

   
**Victor Barros Maciel:** né? Então a gente teria, a gente tava, a gente tinha um caminho ali começando por renegociação avançada, flexibilizar a renegociação avançada, eh, pelo recupere que já tem o fronte definido ali. Então isso eh era o que tá tava sendo esboçado ali. E se aí foi até falado que a gente não parou, mas a gente parou, né? A partir do momento que falaram: "Ó, vamos tentar definir aqui uma arquitetura mais a média longo prazo para essa solução, a gente parou. Hoje, eh, collections não tem nada priorizado para combo de renegs, a gente tá focando em outras iniciativas. Então, em collections está parado.  
**Gabriela Marques:** Aí duas coisas só complementando aí, Vitor. Primeiro, eu acho que a gente tem que retomar, só que aí paraa gente retomar o assunto precisa tá organizado e eu acho que é um pouco do que a gente conversou aqui, né, para essa reunião de sexta-feira. E aí se aí vejam o que que vocês acham, né? Tipo, são muitas regras de negócio, né? É um é um assunto que ele é ele é denso, né? vai envolver o time de cobrança, vai envolver o time lá de crédito.  
   
 

### 00:45:14

   
**Gabriela Marques:** São muitas coisas de regras do que pode e do que não pode pra gente pensar. Não sei se vale a pena a gente ir, por exemplo, com um caso de uso. Não sei se é o tipo de entrega que daria pra gente pegar, por exemplo, Reneg Avançada, que é essa que você comentou, que é o que o time tava olhando mais próximo. Será que dá para ter um caso de uso de Reneg avançada e a gente vê como que, enfim, o sistema se comporta, como que vai ficar a experiência do cliente e tudo? De repente a gente pode ir nessa linha. E outra coisa que eu acho super importante, que a gente vem falando desde o início, mas eu não vi ainda, é métrica. Essa iniciativa precisa nascer com métrica. É uma iniciativa que ela é muito grande. É uma iniciativa que ela tem muitas muitas expectativas no que diz respeito ao negócio de de vindo com ela. Então ela precisa nascer com métrica. O que que quais métricas a gente quer mexer o ponteiro? é métrica de custo de crédito, é métrica de cliente não voltar a ficar inadimplente, é métrica de evitar rolagem para cliente, é métrica de cliente adimplente, continuar adimplente. Então, todas essas métricas, a iniciativa tem que nascer com elas.  
   
 

### 00:46:29

   
**Gabriela Marques:** A gente precisa conseguir medir o que que a gente vai entregar. E aí vai ser um trabalho em conjunto, obviamente, com os times ali de negócio. Então, por favor, não se esqueçam das métricas. Yeah.  
**Ana Lucia:** É um exercício que eu acho que já valeria nessa iniciativa, eh, a gente começar a exercitar essa quebra dessas regras, mesmo as que já tem ali nesses dois pontos que a gente falou. O que que é risco, decisão? e a gente até já pensar em plugar no motor até pra gente ir e ir vendo como é que seria essa questão com o time de motores, com o time de crédito. E tem esse outro set de regras de desconto, etc e tal, que nesse exercício a gente já precisaria pensar onde ficar, né? E aí de repente a gente já consegue ir evoluindo um pouco em cima da da sugestão do Aurélio aqui que ele fez falando com vários de vocês. Uma dúvida que eu fiquei só no desenho lá, Aurélio, eh, e aí é uma dúvida que eu tenho que acho que o o César, o time aqui consegue ajudar, é hoje quando a gente gera uma reestruturação, que é uma RENEG, que precisa de um aditivo, tem casos que a gente precisa enviar aditivo pro cliente, tem casos que que não, né, nas renegociações, tem casos que a gente pode só fazer alteração e tem casos que a gente tem que enviar um aditivo pro cliente.  
   
 

### 00:48:00

   
**Ana Lucia:** gente assinar, certo?  
**Hudson Silva:** Mas de benefício que não precisam alguns tipos de benefício, mas auto e home de regra todos precisariam assim.  
**Ana Lucia:** Aí, olhando  
**Hudson Silva:** Yeah.  
**Ana Lucia:** pro desenho seu ali, Aurélio, esse fluxo que precisa de um aditivo, mas que não é um top, não volta para BU, né? Ele fica  
**Aurelio Saraiva:** Não,  
**Ana Lucia:** aqui dentro, né? Porque eu não tenho alteração de valor de empréstimo, certo?  
**Aurelio Saraiva:** isso, isso fica aqui dentro que não tem desbolse, não tem alteração de valor ou nada, né?  
**Ana Lucia:** É.  
**Aurelio Saraiva:** Fica dentro da estrutura. É o que já funciona hoje já, né? Teoricamente já tá no próximo.  
**Ana Lucia:** É, eu acho que no desenho vale de alguma forma só a gente deixar explícito isso, porque pode gerar confusão, como ali tá escrito aditivo, né? Dá a impressão de que todo aditivo que a gente for gerar tem que voltar para Biitivo ali é só topup, né?  
**Hudson Silva:** Pera, se o se o aditivo tiver intrinsecamente  
**Ana Lucia:** Yeah.  
**Hudson Silva:** ligado à alteração de valor, eu acho que teria que voltar, porque mesmo que o cliente não assine, ele altera o valor também, tá?  
   
 

### 00:48:55

   
**Hudson Silva:** Eu vou te dar um exemplo da extensão de prazo, por exemplo, você aumenta o contrato, diminuir a parcela, então muda o prazo do contrato. Então, se esse for o fator determinante que tem que voltar para BU, sim, tem que voltar.  
**Aurelio Saraiva:** Não, mas muda o saldo devedor, o saldo que se eu pegar o saldo devedor do cliente vai mudar, tá? É, é, é  
**Hudson Silva:** Não,  
**Aurelio Saraiva:** que eu di  
**Hudson Silva:** sal  
**Aurelio Saraiva:** assim,  
**Hudson Silva:** devido  
**Aurelio Saraiva:** eh,  
**Hudson Silva:** não.  
**Aurelio Saraiva:** volto para BU  
**Hudson Silva:** Só devido  
**Aurelio Saraiva:** se eu  
**Hudson Silva:** não.  
**Aurelio Saraiva:** alter saldo devedor, tá? Se eu alterar o devedor, deveria voltar para lá.  
**Hudson Silva:** Perfeito.  
**Aurelio Saraiva:** Por quê? Porque  
**Hudson Silva:** Aqui  
**Aurelio Saraiva:** o eh, basicamente é um eh precisa analisar o risco da da alteração, mas se eu tô só mudando o plano de parcela  
**Hudson Silva:** tá bom.  
**Aurelio Saraiva:** com  
**Hudson Silva:** Beleza,  
**Aurelio Saraiva:** sal devedor igual, a taxa de juros é igual, mantém igual.  
**Cezar Gabriel Heinen Zaleski:** É, pelo pelo desenho ali, eu tinha entendido.  
   
 

### 00:49:35

   
**Cezar Gabriel Heinen Zaleski:** Aurélio,  
**Hudson Silva:** boa.  
**Cezar Gabriel Heinen Zaleski:** você me corrige. Acho que era só por por hora seria top, né, a experiência para voltar para BU.  
**Aurelio Saraiva:** Só  
**Cezar Gabriel Heinen Zaleski:** O restante continua no fluxo aqui, né?  
**Aurelio Saraiva:** sim, por hora top. Eh, e aí pode ter outros casos no futuro que a gente já tinha conversado ali algumas que era, como é que eu faço renegociação de contratos que são complexos da gente fazer fazer alteração no fundo, né? onde  
**Cezar Gabriel Heinen Zaleski:** Mhm.  
**Aurelio Saraiva:** eu vou lá, é que seja melhor eu gerar um novo contrato e gerar um novo contrato e da baixa do contrato antigo, né? Mas tem uma decisão  
**Cezar Gabriel Heinen Zaleski:** Entendi.  
**Aurelio Saraiva:** que aí tem que tá ali dentro do do componente, né?  
**Ana Lucia:** Beleza, gente? Só para próximos passos vou explicar para vocês. Então, a gente tem um alinhamento com alguns stakeholders que eles também tão, a gente precisa alinhar um pouco também de papéis, algumas coisas ali com eles, eh, que estão envolvidos aqui. Eh, vou pedir para vocês ficarem de fato muito à vontades ali de sugerir coisas no material, colocar comentários e afins.  
   
 

### 00:50:42

   
**Ana Lucia:** E aí eu acho que quando ali por volta até de quarta-feira, quando a gente tiver material um pouquinho mais redondo, a gente puxa mais uma meia horinha desse grupo para ver só a gente tá com martelo batido, todo mundo com os mesmos entendimentos e aí a gente segue, tá bom? M.  
**Valdeli Moscatelli:** Eu só queria perguntar como é que a gente vai trabalhar agora com a prioridade de collection. A gente vai ter que chamar todos os stakeholders e apresentar o que a gente tá fazendo e se a gente vai mudar a rota agora.  
**Gabriela Marques:** Mas Val, eu acho que a gente pode talvez fazer isso depois da reunião com o Sérgio. Eu acho que primeiro é vamos organizar o tema e tipo ver o que que tá faltando, quem vai precisar fazer o quê. a gente usa a semana que vem para isso. Aí na reunião de sexta-feira, na Lua, eu acho que a gente pode dar esse tom do tipo, olha, isso aqui é o que precisa ser feito, o tema não tá andando, o a gente teve que dar alguns passos para trás e tudo mais, como é que nós vamos fazer? E aí acho que depois a gente pode falar novamente de priorização, mas eu acho que agora eu não mudaria a rota do time. Acho que vale a pena a gente organizar, ver o que que tá faltando, quem precisa fazer o quê e aí a gente fala na semana que na na outra, né, depois da reunião com o Sérgio.  
   
 

### 00:52:07

   
**Gabriela Marques:** O que que vocês acham?  
**Ana Lucia:** Mas  
**Valdeli Moscatelli:** Tá.  
**Ana Lucia:** qual que é a tua preocupação, Val?  
**Valdeli Moscatelli:** É  
**Ana Lucia:** O  
**Valdeli Moscatelli:** porque tá parado. É o que é o que o Vittor trouxe. Tá parado. Porque quando levantou a mão falando, gente, vamos dar um passo atrás, ver se a gente tá fazendo a coisa certa. Eh, a gente parou porque era para olhar para isso e agora aqui eh eu tô entendendo que não era paraa gente ter parado.  
**Ana Lucia:** Não, vamos lá. O ponto não é, não vamos parar completamente, mas também não é vamos fazer tudo isso aqui para depois começar a entregar. É assim, vamos ter uma conversa para fechar uma visão e a gente começar a construir as coisas em algo que vai se construindo em cima desse desenho para ir evoluindo nessa direção no futuro, entendeu?  
**Valdeli Moscatelli:** Então eu entendi a ideia aqui, só que a gente já tava no meio do caminho e a gente parou,  
**Ana Lucia:** Sim, ia ter que refazer um monte de coisa.  
**Valdeli Moscatelli:** mas eu acho que não vai refazer. Se é pra gente continuar e entregar o quanto antes para já colocar em produção e já começar a funcionar no recupera, é seguir o que a gente já tava fazendo.  
**Gabriela Marques:** É, eu acho que o ponto da Val é que como o time parou de olhar na Lua, outras coisas entraram como prioridade,  
**Valdeli Moscatelli:** Sim.  
**Gabriela Marques:** entendeu? Então aí por isso que a minha sugestão é, como tá parado, vamos organizar o tema, ver o que tá faltando, quem vai fazer o quê na nossa visão de curto prazo e aí depois a gente vai ter que falar de prioridade. Falou: "Olha, vamos lá.  
**Ana Lucia:** Beleza, gente. Valeu. Obrigada aí.  
   
 

### A transcrição foi encerrada após 00:54:22

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
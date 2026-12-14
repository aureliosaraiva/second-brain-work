# ð Observações  

 mai. 12, 2026

## \[Trust\] Planning

convidado [Henrique Luiz Sousa](mailto:henrique.sousa@creditas.com) [Financial Risk - Trust Squad](mailto:financial-risk-trust-squad@creditas.com)

Anexos [\[Trust\] Planning](https://calendar.google.com/calendar/event?eid=M2trOTBuNHZndHBzaXYwNXY2ZWcwZzEzOWlfMjAyNjA1MTJUMTcwMDAwWiBoZW5yaXF1ZS5zb3VzYUBjcmVkaXRhcy5jb20)

Registros da reunião [Transcrição](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?usp=drive_web&tab=t.2obkh29g6peb) 

  
  

### Resumo

Reunião definiu arquitetura de documentos não estruturados via integração de componentes e foco na migração centralizada.  
  
**Arquitetura e Documentos**  
Decidiu-se que comprovantes de renda e residência serão tratados como componentes de documentos não estruturados. Esta abordagem evita duplicação de código ao unificar a captura no Mini App.  
  
**Desafios de Migração**  
Riscos de cronograma em Q3 limitam o uso de automação com IA na migração. A complexidade do Backend for Frontend exige refatoração detalhada em vez de automação simples.  
  
**Estratégia de Implementação**  
A criação de um novo componente para documentos não estruturados ocorrerá primeiro para evitar dependências de backend. A migração da biometria foi pausada para otimizar o foco no orquestrador.

  
  

### Próximas etapas

  - \[Guilherme Malinski\] Publicar Links: Incluir link do épico e demais recursos no canal da equipe.
  - \[Guilherme Malinski\] Finalizar Telas: Trabalhar com Erika para concluir o design das telas de renda estável e instável.
  - \[Guilherme Malinski\] Refinar Renda: Apresentar o refinamento do componente de renda e do backoffice ainda nesta semana.
  - \[Thiago Lobo Da Silva\] Agendar Refinamento: Marcar 1,5 hora para refinar os dois spikes (orquestrador de documentoscopia e o spike do Akira) ainda nesta semana.
  - \[Luiz Morais\] Continuar Biometria: Dar prosseguimento ao trabalho de migração full do componente de biometria.
  - \[Gustavo Akira Uekita\] Puxar Spike: Iniciar o spike de desenvolvimento das telas de comprovante de residência.
  - \[Henrique Luiz Sousa\] Resumir Alinhamento: Enviar resumo da estratégia de implementação para o Aurélio na thread de discussão.

  
  

### Detalhes

  - **Discussão sobre Mudança de Planos e Componentes de Documentos**: A reunião começou discutindo uma possível mudança de planos sobre se os componentes de comprovante de renda e residência seriam separados ou inseridos dentro do documento CP ([00:00:00](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.qqdtli3orcrv)). Luiz Morais perguntou se o comprovante de renda e residência nasceria no \*monorepo\* ([00:02:10](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.p9lc6wrpab20)). Gustavo Akira Uekita e Luiz Morais discutiram a natureza das capturas de documentos e concluíram que faria mais sentido que todos fossem tratados como tipos de captura de documentos, em vez de criar um novo componente para cada provedor ([00:03:07](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.pmbyidchpfdn)).
  - **Integração de Componentes e Padrão de Documentoscopia**: O grupo ponderou que a separação dos componentes de captura de documentos pode causar desvio do padrão atual e levantar a necessidade de renomear o componente de documentoscopia para algo mais genérico, como componente de captura de documentos de identidade ([00:04:10](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.vtmv2f6ep72)). Luiz Morais sugeriu uma conversa com "Gui" para entender se, a nível de negócio, documentação estruturada e comprovante de renda/residência seriam consideradas coisas distintas.
  - **Reutilização de Código na Experiência do Usuário (UX)**: Houve um consenso de que, para a experiência do \*lead form\*, colocar a lógica de comprovante de renda/residência junto ao componente de documentoscopia faria sentido, pois não criaria tanta diferença na chamada (apenas o tipo de documento seria uma \*flag\* diferente). Isso evitaria a replicação de código e retrabalho, mantendo a responsabilidade e granularidade das coisas controladas, incluindo o \*backend for frontend\* (BFF) ([00:05:28](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.glwgw7931hw0)).
  - **Conclusão sobre Domínio e Captura de Documentos**: A conclusão técnica é que comprovante de renda e residência devem ser considerados componentes de documentoscopia, pois "tudo é documento" e "tudo é uma captura de documento" ([00:06:30](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.pkaxa7kerfgz)). O grupo concordou que a arquitetura deve se basear no que o \*Mini App\* (MFE) de documentoscopia faz, ou seja, a captura de documentos ([00:07:36](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.h40movbu8d)).
  - **Recomendações de Criação e Migração de Componentes**: Henrique Luiz Sousa se juntou à discussão e confirmou o entendimento de que os comprovantes de renda e residência são parte do \*Mini App\* de documentoscopia. O ideal seria criar os componentes dentro do \*Mini App\* de documentoscopia e depois migrar o \*Mini App\* completo para o novo repositório, aproveitando a reutilização e mantendo a união conceitual ([00:08:36](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.70b2l4w8x3kc)).
  - **Discussão sobre Uso de IA na Migração e Riscos**: Henrique Luiz Sousa mencionou um comentário anterior de "Aurélio" sobre usar inteligência artificial (IA) para a migração, mas o grupo considerou que o tempo era um fator limitante ([00:09:42](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.mxvgqitocdyu)). Luiz Morais reforçou que já fizeram o cálculo da migração considerando o uso de ferramentas de automação, mas o tempo ainda estava no limite, o que poderia colocar em risco a entrega dos componentes em Q3 ([00:11:12](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.voh0s2jq6z3y)).
  - **Contexto e Complicações da Migração**: Gustavo Akira Uekita explicou que o maior desafio na migração não é a tecnologia em si (onde a IA poderia ajudar), mas o contexto do problema e o \*refactoring\* grande do entorno que seria necessário ([00:12:00](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.b3fs4s8drofx)). O grupo concordou que as tarefas de migração são as mais complicadas devido às alterações no BFF e no fluxo atual ([00:39:10](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.383hag9ljckz)).
  - **Proposta de Migração e Criação de Componentes**: Guilherme Malinski e o grupo discutiram a possibilidade de migrar apenas a documentoscopia e se isso liberaria a criação das telas de residência e renda ([00:20:50](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.9lhyx2snq08)). Embora as tarefas não sejam bloqueantes, fazê-las simultaneamente aumentaria o tempo e dificultaria o contexto.
  - **Reaproveitamento e Estrutura no Mini App de Documentoscopia**: O debate se concentrou em se a separação seria conceitualmente válida para o negócio, já que tecnicamente seria desfavorável devido à duplicação de código e telas (como as de "bem-vindo", \*polling\*, sucesso e erro) ([00:16:48](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.ni6y484hu2y8)) ([00:21:56](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.396aq5sl1x1)). Luiz Morais argumentou que a separação forçaria a criação de toda a estrutura, \*hooks\* e a repetição de arquivos, o que seria desnecessário ([00:22:57](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.eejtptyzyg7q)).
  - **Detalhes Técnicos da Orquestração e SDKs**: Luiz Morais explicou que, ao separar, o reaproveitamento de componentes internos do MFE, como \*hooks\* e configurações de SDK, seria perdido ([00:24:18](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.7ntb8qvxmud6)). A orquestração da inicialização e do \*setup\* dos SDKs é feita dentro do componente de ingestão, e a criação de outro MFE exigiria a duplicação dessa estrutura ([00:25:13](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.2a9a7tii5pox)).
  - **Esclarecimento sobre Tipo de Captura (Upload vs. Tempo Real)**: Guilherme Malinski esclareceu que a captura de renda e residência não seria em tempo real, mas sim por \*upload\* de documento, o que não demandaria a estrutura completa de inicialização de captura em tempo real. No entanto, Gustavo Akira Uekita respondeu que a orquestração envolve o início da captura, seja por \*upload\* ou câmera ([00:26:11](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.lxo6kztkfl0)).
  - **Separação de Domínios por Tipo de Documento**: Luiz Morais e Gustavo Akira Uekita concordaram em uma nova visão para a separação de domínios ([00:31:59](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.gbo02sb2qbvc)). Eles propuseram dividir entre documentos estruturados (como documentos de identidade) e documentos não estruturados (como renda e residência), o que justificaria um novo \*widget\* e tornaria a plataforma mais escalável ([00:33:04](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.ig4h5yjheqg)). Essa separação também aliviaria a dependência de \*backend\* ([00:36:42](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.gsmhfrf17han)).
  - **Plano de Ação e Próximos Passos (Biometria, Migração, Spikes)**: Foi decidido que a criação do novo componente de documentos não estruturados (renda e residência) seria mais simples e seria feita primeiro, pois não exige mexer no BFF atual ([00:39:10](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.383hag9ljckz)). Luiz Morais sugere que o componente de biometria seja trabalhado mais tarde, já que ele exige modificações no BFF acoplado ao documentoscopia ([00:38:01](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.dq43pd4785pk)). Thiago Lobo Da Silva irá agendar 1h30 para refinar os \*spikes\* do orquestrador de documentoscopia e o que Gustavo Akira Uekita fez ([00:49:03](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.baunlbu22t3l)).
  - **Nomenclatura do Novo Componente**: O novo componente será chamado de "documentos não estruturados". O termo "comprovantes" foi descartado por ser muito restrito, visto que outros tipos de documentos (como certidão de nascimento) podem ser adicionados futuros ([00:49:50](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.c0v526p6402)).
  - **Atualização de Tarefas e Foco**: Gustavo Akira Uekita paralisaria a migração de I (biometria), que era uma tarefa grande ([00:50:48](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.1wz9j8jgiftl)). Luiz Morais irá focar na migração \*full\* de documentoscopia (incluindo BFF) para mapear tudo de uma vez. A migração de biometria e documentoscopia será tocada em conjunto, visto que o custo maior é o BFF, que já está unido ([00:51:32](https://docs.google.com/document/d/1F73QLorY-2xm0MFio7C85-E_y_nRbfDlQf8OnMWYeCM/edit?ouid=108913238464406425154#heading=h.gj9rxkk0m9kk)).

  
  

*Revise as anotações do Gemini para checar se estão corretas.* [*Confira dicas e saiba como o Gemini faz anotações*](https://support.google.com/meet/answer/14754931)

*Como está a qualidade de* ***destas observações?*** [*Responda a uma breve pesquisa*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=XwLYzGQKEVK7MKoDI2EtDxIXOAIIigIgABgFCA&detailid=standard&screenshot=false) *para nos dar seu feedback, incluindo o quanto as observações foram úteis para o que você precisa.**  
*

# ð Transcrição*  
*

 12 de mai. de 2026

## \[Trust\] Planning - Transcrição

### 00:00:00

   
**Thiago Lobo Da Silva:** E aí?  
**Gustavo Akira Uekita:** Fala, cara. Tranquilo.  
**Thiago Lobo Da Silva:** Tranquilo.  
**Gustavo Akira Uekita:** Aparentemente mudança de planos, né?  
**Thiago Lobo Da Silva:** Pois é.  
**Gustavo Akira Uekita:** Eh, a gente vai ter que decidir se a gente vai mudar a renda de residência realmente vão ser componentes separados. ou se a gente vai colocar dentro de documento CP.  
**Thiago Lobo Da Silva:** Deixa eu ver aqui. M.  
**Gustavo Akira Uekita:** Aí assim é como se eu não esperasse. A única questão era que, tipo, o pessoal queria um stepper lá, que eu não entendi ainda muito bem para que que serve, mas é que não faz sentido na minha cabeça, mas quando a gente analisando assim não é muito proveitoso a gente fazer porque primeiro a gente pode simplesmente se precisar de documentoscopia, por exemplo, a gente pode puxar o puxar o componente como puxar no componente de biometr Então não é se precisar mesmo,  
**Thiago Lobo Da Silva:** Угуm.  
**Gustavo Akira Uekita:** a gente só puxa e depois a gente migra tudo. A única questão que fica na minha cabeça é que tipo a gente até que perdeu um tempo até que bom fazendo as coisas aqui.  
**Thiago Lobo Da Silva:** É,  
   
 

### 00:02:10

   
**Gustavo Akira Uekita:** Ai cara, como tá a casa nova, car?  
**Thiago Lobo Da Silva:** vamos conseguir aproveitar o final de semana aí para dar uma ajustada. Legal.  
**Gustavo Akira Uekita:** Uhum.  
**Thiago Lobo Da Silva:** Aí tá, não tá 100% ainda, né? Mas com o tempo.  
**Gustavo Akira Uekita:** Just.  
**Luiz Morais:** Boa tarde, pessoal.  
**Gustavo Akira Uekita:** Boa tarde,  
**Thiago Lobo Da Silva:** Boa tarde, Luiz.  
**Gustavo Akira Uekita:** beleza?  
**Luiz Morais:** Beleza. Quem tá acompanhando no grupo lá?  
**Gustavo Akira Uekita:** Então está acompanhando?  
**Luiz Morais:** A  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** Não é como se não esperasse  
**Luiz Morais:** perguntou se o comprovante de renda e residência já vai nascer no monorrel. É algo que a gente não tinha pensado, estávamos fazendo outra coisa. Mas assim, um cálculo de pão, que é que vocês acham? Acho que já dá para começar no  
**Gustavo Akira Uekita:** cara,  
**Luiz Morais:** mano,  
**Gustavo Akira Uekita:** é que tem duas coisas pensando. Primeiro, a gente faz realmente dividir os os componentes e por porque  
**Luiz Morais:** tem que dividir assim. Quem lá em cima ele orientou a misturar e depois é separado no  
   
 

### 00:03:07

   
**Gustavo Akira Uekita:** não faz sentido.  
**Luiz Morais:** final.  
**Gustavo Akira Uekita:** É que não faz sentido. Por quê?  
**Luiz Morais:** Hum.  
**Gustavo Akira Uekita:** São primeiro, são dois tipos de são dois tipos de captura de de documentos de qualquer jeito.  
**Luiz Morais:** Eles são documento, eles são doidos que tinha de documentoscopia no caso,  
**Gustavo Akira Uekita:** Sim, é, são duas capturas de documentos,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** eles só são providers diferentes captura. É como se a gente tivesse separando, por exemplo, pro Ser, assim, sei lá, o componente Serasa. Seria meio  
**Luiz Morais:** tem fazer renda residência dentro do do MFE de documentoscopia,  
**Gustavo Akira Uekita:** estranho.  
**Luiz Morais:** depois migrar o MFE de documentoscopia para o  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** monoret.  
**Gustavo Akira Uekita:** É que é que faz mais sentido porque, por exemplo, senão a gente vai fazer um componente para cada provedor novo.  
**Luiz Morais:** É.  
**Gustavo Akira Uekita:** Penso assim,  
**Luiz Morais:** Uhum.  
**Gustavo Akira Uekita:** se no futuro a gente capturar outro tipo de documento, a gente vai criar mais um componente?  
**Luiz Morais:** Iso.  
**Gustavo Akira Uekita:** É, é que senão a gente, senão a gente vai ficar espalhando uma coisa e o componente de documentoscopia em si já fica meio estranho também, né?  
   
 

### 00:04:10

   
**Gustavo Akira Uekita:** Ele vai ficar descolado da do padrão. Senão a gente vai ter que também mudar o nome para docum de document, né? Em vez de ser documentoscopia em si, seria um componente de captura de documentos de identidade, né? Eh, isso é uma questão, né? A gente teria que pensar se faz sentido mesmo a gente separar em vários  
**Luiz Morais:** Por causa das dependências,  
**Gustavo Akira Uekita:** componentes.  
**Luiz Morais:** ele usa, ele vai usar 60% do tem do back deck de documentoscopia, né?  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** Né?  
**Gustavo Akira Uekita:** Na verdade é 90%.  
**Luiz Morais:** Medback. Agora não faz sentido porque a gente teria que separar ele de documentoscopia. Acho que faz sentido uma conversa com o Gui, talvez para entender se a nível de  
**Gustavo Akira Uekita:** Oh.  
**Luiz Morais:** negócio vai considerar documento estruturado, esses outros como um coisa e rende residência como outra coisa, né?  
**Gustavo Akira Uekita:** Apesar de que  
**Luiz Morais:** Porque vai ser o mesmo, ter o mesmo back, não faria diferença.  
**Gustavo Akira Uekita:** é  
**Luiz Morais:** Então justificar para ele que a gente vai usar 70, 80% da nossa no mesmo API não muda nada porque a API não vai mexer.  
   
 

### 00:05:28

   
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** A experiência do lead form, vocês concordam, se a gente vai colocar junto ou separado, né?  
**Gustavo Akira Uekita:** M.  
**Luiz Morais:** Porque, por exemplo, se a pessoa tem que subir, fazer biometria, subir documentos e aí espera, nem sempre vai fazer renda de residência, faz sentido separar, porque rende residência pode ser um step que vai vir depois do nosso vai vir outro step de outra BU, quem sabe e lá na frente no lead chamar o de documentoscopia.  
**Gustavo Akira Uekita:** É, é que no final vai dar na mesma, porque se você for pensar, ele só ele vai fazer três chamadas de widgets diferentes de qualquer forma. E por exemplo,  
**Luiz Morais:** É  
**Gustavo Akira Uekita:** se ele chamar o é só chamar o de documentoscopias com outro doc.  
**Luiz Morais:** uma flag aí, né?  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** Pera aí.  
**Gustavo Akira Uekita:** Não teria tanta diferença para fazer chamada.  
**Luiz Morais:** A gente teria que ter a reutilização. É verdade.  
**Gustavo Akira Uekita:** É porque é  
**Luiz Morais:** Faz mais sentido reaproveitar, né? Senão a gente vai ter questão de responsabilidade,  
**Gustavo Akira Uekita:** retrabalho,  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** a gente vai separar demais, tipo, vai ser muito granular as coisas.  
   
 

### 00:06:30

   
**Luiz Morais:** ão de  
**Gustavo Akira Uekita:** Código,  
**Luiz Morais:** código.  
**Gustavo Akira Uekita:** próprio BFF também ia ser, a gente teria que replicar entre aspas.  
**Luiz Morais:** Todas as questões de pol de página de sucesso, página de euro, pode ser a mesma só mudando o conteúdo.  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** E senão a gente vai ficar muito preso à questão de tipo assim, ah, vamos fazer isso, vamos fazer aquilo. E a gente ia ia começar a se perder porque vai ter muitos componentes. Aí a gente muda para um, depois a gente vai ter que mudar no outro, depois vai ter que mudar no outro. Se a gente muda o backend, a gente vai ter que se preocupar em quebrar três componentes diferentes. Então, eh, fica um pouco complicado esse pensamento, sabe?  
**Luiz Morais:** sentido a gente considerar que render residência são componentes de documentoscopia,  
**Gustavo Akira Uekita:** Ã,  
**Luiz Morais:** criá-los dentro do MFE de documentoscopia, e depois migrar o MF,  
**Gustavo Akira Uekita:** sim. É, é, é porque se a gente for pensar, né?  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Eh, tudo é documento, todos tudo é uma captura de documento.  
   
 

### 00:07:36

   
**Gustavo Akira Uekita:** A gente a gente se baseia no que o MF faz, não no que não não conceito, né?  
**Luiz Morais:** Vamos ver se Henrique concorda também. Henrique, o Aurélio perguntou se dá  
**Gustavo Akira Uekita:** E o Henrique cliccou no lugar errado.  
**Luiz Morais:** é raro, mas acontece.  
**Gustavo Akira Uekita:** É, mas acontece  
**Luiz Morais:** Pronto. Henrique perguntou se o de renda e residência a gente migraria primeiro,  
**Gustavo Akira Uekita:** bastante.  
**Luiz Morais:** mas o que a gente tá vendo aqui é que renda e residência são componentes do min de documentoscopia. Então, faria sentido aí de criar esses componentes dentro do Minef de documentoscopia e depois migrar o Minef de documentoscopia. Claro concorda? É  
**Henrique Luiz Sousa:** Cara, tá tá meio estranho o meu áudio.  
**Luiz Morais:** o  
**Henrique Luiz Sousa:** Não sei se é meu fone. Eu não consegui entender bem. Pera aí.  
**Gustavo Akira Uekita:** M.  
**Thiago Lobo Da Silva:** É, para mim tá normal  
**Gustavo Akira Uekita:** para para mim tá normal  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** agora.  
**Henrique Luiz Sousa:** aumentei o som aqui. Fala, por favor. Eh,  
**Gustavo Akira Uekita:** também.  
   
 

### 00:08:36

   
**Henrique Luiz Sousa:** ele perguntou lá dos comprovantes, né, se a gente ia já fazer no no repo novo, mas eles são ele é do mini app de documentoscopia,  
**Luiz Morais:** Isso,  
**Henrique Luiz Sousa:** então só dá para fazer lá se migrar,  
**Luiz Morais:** isso, isso.  
**Henrique Luiz Sousa:** né?  
**Luiz Morais:** O ideal é a gente criar os componentes no Mini App e depois migrar o Min.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Eh, por que isso? Primeiramente por causa da reutilização das nossas do que já tá pronto, né? Ficaria mais fácil da gente fazer a questão de desenvolvimento. Segundo pelo pela junção conceitual mesmo, né? Ah, no final de tudo são capturas de documentos. Nosso MFE de documentos é para captura de documentos. Não faria muito sentido a gente separar isso. Isso seria questão de provedores diferentes, captura, mas a gente não faz diferenciação por isso, né? Hã,  
**Luiz Morais:** recriar várias telas como poem sagem Bem-vindo,  
**Gustavo Akira Uekita:** e seria muita replicação, né? É,  
**Luiz Morais:** dis  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** eu acho que eu travei.  
   
 

### 00:09:42

   
**Henrique Luiz Sousa:** Eu perguntei pro Aurélio se ele consegue entrar aqui pra gente alinhar isso.  
**Gustavo Akira Uekita:** Beleza. E no geral, tipo, se precisar fazer várias capturas, por exemplo, de ah,  
**Henrique Luiz Sousa:** Так. Yeah.  
**Gustavo Akira Uekita:** eles querem fazer uma captura de de identidade, né, barra renda e residência. Tecnicamente o MF de document é para fazer  
**Luiz Morais:** O parâmetro é que vai dizer qual componente vai renderizar,  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** mas o edit vai ser o mesmo, né? Se a gente separar, nós vamos ter que replicar código e vai dificultar a manutenibilidade. Tem um  
**Gustavo Akira Uekita:** Além de serem as mesmas APS,  
**Luiz Morais:** custo  
**Gustavo Akira Uekita:** né? Backend é o mesmo. Backend,  
**Luiz Morais:** boa.  
**Gustavo Akira Uekita:** principalmente de top manager, de manager.  
**Luiz Morais:** Ele falou que pode tero quando ele chegar a gente só alinha com ele, né? Eu não vou  
**Henrique Luiz Sousa:** Mas ô ô ô pessoal, o ponto que o Aurélio comentou ali de gente usar a IA para fazer essa essa migração,  
**Gustavo Akira Uekita:** O  
**Luiz Morais:** responder.  
**Henrique Luiz Sousa:** a gente não vocês acham que não rola, que vai gerar impacto tão grande assim, porque eh são dois projetos diferentes assim, né?  
   
 

### 00:11:12

   
**Henrique Luiz Sousa:** Mas lá em Contrax a gente, o o Cloud fez todo o processo de migração e em pouco tempo foi virado, sabe?  
**Luiz Morais:** Mon.  
**Gustavo Akira Uekita:** Eh, eu travei ou travou.  
**Henrique Luiz Sousa:** O eu acho que foi o Luiz que travou.  
**Thiago Lobo Da Silva:** Acho  
**Gustavo Akira Uekita:** Boa,  
**Henrique Luiz Sousa:** Luiz,  
**Luiz Morais:** código pra gente tá ouvindo  
**Henrique Luiz Sousa:** você travou.  
**Gustavo Akira Uekita:** Luiz, se você travou,  
**Henrique Luiz Sousa:** A gente não ouviu nada que  
**Gustavo Akira Uekita:** tipo, bem hard.  
**Luiz Morais:** agora o próprio monorrepo,  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** você  
**Luiz Morais:** ele tem eh umas ferramentas que cria código para então é uma coisa que é bem rápido. O problema é que o tempo fica ali no limite, então a gente tá com risco de ultrapassar,  
**Gustavo Akira Uekita:** É, é o contexto, né?  
**Luiz Morais:** a gente conseguiria qualquer coisa a gente trabalha final de semana todo,  
**Gustavo Akira Uekita:** no geral.  
**Luiz Morais:** mas dá fazer,  
**Henrique Luiz Sousa:** não, isso não,  
**Gustavo Akira Uekita:** É aquela hora um a gente faz aquela hora,  
**Henrique Luiz Sousa:** cara.  
**Luiz Morais:** mas é muito no  
**Henrique Luiz Sousa:** Só, só em último caso.  
**Gustavo Akira Uekita:** a gente encaixa.  
   
 

### 00:12:00

   
**Luiz Morais:** limite.  
**Gustavo Akira Uekita:** Ah, é.  
**Henrique Luiz Sousa:** Entendi.  
**Luiz Morais:** Nós já fizemos essa esse cálculo já considerando que estamos usando essas ferramentas  
**Gustavo Akira Uekita:** Não,  
**Henrique Luiz Sousa:** Uhum,  
**Luiz Morais:** todas.  
**Gustavo Akira Uekita:** porque se a gente fizer a migração e,  
**Henrique Luiz Sousa:** entendi.  
**Gustavo Akira Uekita:** por exemplo, as migrações do e do clienta, um refactoring bem grande do que a gente tem atualmente.  
**Luiz Morais:** Eh  
**Gustavo Akira Uekita:** É, é,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** é muito mais sobre o entorno do que o a própria ação em si.  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** O contexto é o que atrapalha. Se não fosse o contexto 100%, o AIA faz maioria das coisas pra gente hoje em dia, mas o contexto em si do problema do da migração é mais a questão do que a gente do que a gente tá vai fazer durante do que realmente o BFF,  
**Henrique Luiz Sousa:** Uhum,  
**Gustavo Akira Uekita:** entre outras questões.  
**Henrique Luiz Sousa:** entendi. Tá bom, tá bom. Não, beleza. Eh, difícil, hein, pô? Cheguei agora, vocês estão me dando problema difícil para resolver,  
   
 

### 00:13:00

   
**Gustavo Akira Uekita:** É.  
**Henrique Luiz Sousa:** hein? Ah,  
**Gustavo Akira Uekita:** Ah, eu e o Luiz,  
**Henrique Luiz Sousa:** tô brincando.  
**Gustavo Akira Uekita:** a gente tava quebrando a cabeça já faz um tempo assim, a gente tá assim, hum,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** difícil.  
**Henrique Luiz Sousa:** E quando a gente fala agora dos componentes,  
**Luiz Morais:** M.  
**Henrique Luiz Sousa:** né, de renda e de endereço, eh, não sei se vocês já chegar, vocês chegaram a fazer o spike disso, já tem na cabeça solução,  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** não.  
**Gustavo Akira Uekita:** o que que acontece? A gente ia fazer spikes, né? Todo mundo a gente lembra.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Ã, eu não se o que que aconteceu no meio do caminho, pessoal, que a gente não fez.  
**Luiz Morais:** O Aurélio tinha recomendado fazer a migração primeiro e aíração  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** a migração antes, né? Aham. Tá. Então, beleza.  
**Gustavo Akira Uekita:** A gente ia conversar com a Érica,  
**Henrique Luiz Sousa:** Eh,  
**Gustavo Akira Uekita:** né, que que ela tinha feito as  
   
 

### 00:13:49

   
**Henrique Luiz Sousa:** não,  
**Luiz Morais:** Não.  
**Henrique Luiz Sousa:** não tava fechado ainda,  
**Gustavo Akira Uekita:** telas.  
**Henrique Luiz Sousa:** né? Tinha alguma indefinição lá que relacionado ao OCR até eu sair. Tá bom. Ã, tá.  
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** Eu tô pensando na pergunta que o Aurélio fez se esses dois componentes novos nasceriam lá ou não, né? Mas aí pensando, a gente eh imagino que a gente vai ter uma experiência separada para cada um deles. Cada um deles vai ser um app dentro do CJ e eles utilizariam a o a  
**Gustavo Akira Uekita:** M.  
**Henrique Luiz Sousa:** ingestão como um componente na experiência,  
**Gustavo Akira Uekita:** Eh,  
**Henrique Luiz Sousa:** né,  
**Gustavo Akira Uekita:** eh,  
**Henrique Luiz Sousa:** ou não?  
**Gustavo Akira Uekita:** o que o que que aconteceria? Eles teriam três, eles teriam eles teriam que chamar cada um deles, né, de acordo com a experiência. Eles teriam que gerar ingestões diferentes,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** provavelmente, para cada um deles. Ou seja, eles vão ter que gerar um doid aqui,  
**Henrique Luiz Sousa:** Uhum.  
   
 

### 00:14:47

   
**Gustavo Akira Uekita:** um doid aqui, um doid aqui.  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Aí eles vão ter que fazer a captura e e aí por diante  
**Henrique Luiz Sousa:** É. E eles usaria e então, mas aí eles usariam o nosso componente de ingestão,  
**Gustavo Akira Uekita:** é  
**Henrique Luiz Sousa:** né, na integrando na experiência. Então, a gente pode desenhar os dois já no no repositório novo.  
**Luiz Morais:** Mas para isso é teria que separar para fazer isso.  
**Gustavo Akira Uekita:** poder a a grande questão é a seguinte.  
**Henrique Luiz Sousa:** Hã,  
**Gustavo Akira Uekita:** Ã o eh o que que seria o o que a gente tá mais sobre conceito,  
**Thiago Lobo Da Silva:** Так.  
**Henrique Luiz Sousa:** é o FR.  
**Gustavo Akira Uekita:** né? Qual é o conceito que a gente quer abranger?  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** É por tipo de documento. Aí a gente pode separar, por exemplo, o documento ZP agora vira um documento de de identidade. Aí você vai ter os o componente de documento de de renda e documento de residência. Aí, beleza, a gente fez a separação conceitual a partir disso. Ou a gente faz a separação conceitual a partir de captura dentro de documentos, que era a ideia inicial de documento Z, que era fazer todas as capturas dentro daquele  
   
 

### 00:15:44

   
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** Agora é o meu  
**Henrique Luiz Sousa:** Cara, não. A, eh, a captura é uma coisa,  
**Gustavo Akira Uekita:** componente.  
**Henrique Luiz Sousa:** a experiência é outra.  
**Luiz Morais:** V.  
**Henrique Luiz Sousa:** O documento CP não precisa ter toda a experiência dentro dele. O componente que faz a captura pode ser injetado em outro componente,  
**Gustavo Akira Uekita:** Pô, é,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** é que a página tá em documento Z na teoria.  
**Luiz Morais:** Já tem pronta, entendeu? Ao meu ver, mesmo ajustando aí conceitualmente, a gente iria adicionar complexidade,  
**Gustavo Akira Uekita:** Uhum.  
**Luiz Morais:** custo e manutenção desnecessário, porque a gente teria que criar muita coisa que já está pronta e a gente teria que ter ela em dois lugares, manter em dois lugares. Então eu também aumentarei o custo de manutenção e  
**Gustavo Akira Uekita:** É, é, é porque, tipo assim,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** uma coisa é a experiência fora e a experiência dentro.  
**Luiz Morais:** desenvolvimento.  
**Gustavo Akira Uekita:** A experiência dentro, a gente tem as nossas páginas que já existem documento Z, que é a página de ã bem-vindo, pollem, carregamento, sucesso, erro, etc.  
   
 

### 00:16:48

   
**Gustavo Akira Uekita:** Exato. O que que aconteceria? a gente teria que replicar nos três se fosse três componentes  
**Luiz Morais:** Isso.  
**Gustavo Akira Uekita:** diferentes.  
**Henrique Luiz Sousa:** Mm.  
**Thiago Lobo Da Silva:** Tem que ser, tem que ser do início ao fim, tipo, até a resposta se tá OK. O produto não pode substituir isso.  
**Gustavo Akira Uekita:** E e eh eh o que que acontece? A o tem dois caminhos também. A gente pode, a gente tem o fluxo atual, certo? Que tem essas páginas, tudo é o que documents app. Ou seja, do ponto A até ponto B é nosso, é dentro de documento Z. A gente pode delegar isso para pro pro mono e fazer em Shar, beleza? A gente pode sim, só que daí a gente mudaria o que tá atualmente,  
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** entende? Tipo assim,  
**Thiago Lobo Da Silva:** outra construção,  
**Gustavo Akira Uekita:** é o  
**Thiago Lobo Da Silva:** né? Não dá para,  
**Luiz Morais:** M.  
**Thiago Lobo Da Silva:** tipo,  
**Gustavo Akira Uekita:** isso.  
**Thiago Lobo Da Silva:** não tá componentizado suficiente para mudar só a análise, por  
   
 

### 00:17:48

   
**Gustavo Akira Uekita:** É por quê?  
**Luiz Morais:** Eu  
**Gustavo Akira Uekita:** Porque a gente a gente tem o bloco, né?  
**Thiago Lobo Da Silva:** exemplo.  
**Henrique Luiz Sousa:** Só  
**Gustavo Akira Uekita:** Quando a gente faz o importe lá do JS.  
**Luiz Morais:** também não teria como tirar, não, entendeu? Só análise.  
**Gustavo Akira Uekita:** É tirar, tirar a gente até pode, mas se Mas entendem,  
**Luiz Morais:** Mais pegar aqui.  
**Gustavo Akira Uekita:** seria uma mudança de fluxo,  
**Guilherme Malinski:** Yeah.  
**Thiago Lobo Da Silva:** É outra arquitetura, né?  
**Gustavo Akira Uekita:** é outra aritadura. A gente tiraria o fluxo,  
**Thiago Lobo Da Silva:** Tipo,  
**Gustavo Akira Uekita:** a gente teria outras questões a pensar também,  
**Thiago Lobo Da Silva:** não é só copiar e  
**Gustavo Akira Uekita:** não é só tirei a Opa,  
**Thiago Lobo Da Silva:** colar.  
**Henrique Luiz Sousa:** Hum.  
**Guilherme Malinski:** E aí, galera?  
**Henrique Luiz Sousa:** Fala,  
**Gustavo Akira Uekita:** boa tarde,  
**Henrique Luiz Sousa:** Gu.  
**Gustavo Akira Uekita:** Guilherme.  
**Henrique Luiz Sousa:** Boa tarde, Gu.  
**Gustavo Akira Uekita:** Érica.  
**Henrique Luiz Sousa:** Boa tarde, Érica.  
**Gustavo Akira Uekita:** Chegaram numa hora muito  
**Guilherme Malinski:** Foi mal, mano.  
**Gustavo Akira Uekita:** boa.  
   
 

### 00:18:29

   
**Guilherme Malinski:** Tava vendo lá o portal de operação lá que já vai cair a bomba aqui, então tava revisando.  
**Gustavo Akira Uekita:** Nossa, mais uma.  
**Guilherme Malinski:** Ô bênção,  
**Gustavo Akira Uekita:** Pô,  
**Henrique Luiz Sousa:** Três, hein?  
**Gustavo Akira Uekita:** bem,  
**Henrique Luiz Sousa:** Que três, hein?  
**Guilherme Malinski:** hein?  
**Henrique Luiz Sousa:** Pelo amor de Deus.  
**Guilherme Malinski:** Ô glória,  
**Gustavo Akira Uekita:** show de bombas naquela hora.  
**Guilherme Malinski:** esse, graças a Deus tá em Q2 ainda, hein, Henrique? Porque agora é só Q3 mesmo. Já fechamos Q2.  
**Henrique Luiz Sousa:** Eh, estamos com risco em Q2,  
**Guilherme Malinski:** Ai, ai, ai,  
**Henrique Luiz Sousa:** mas a gente eh eh tá  
**Guilherme Malinski:** hein? Que que tá pegando  
**Gustavo Akira Uekita:** Eh, mudança de  
**Guilherme Malinski:** aí?  
**Henrique Luiz Sousa:** rolando uma trad conversando ali,  
**Gustavo Akira Uekita:** coisas.  
**Henrique Luiz Sousa:** alinhando com o Aurélio, Mateus também participou, mas a questão da migração, né, do nosso componente de fronte pro CJ Tools lá, eh a a gente precisa mover o front  
**Guilherme Malinski:** Ja.  
**Henrique Luiz Sousa:** end primeiro e o e o BFF em um segundo momento por causa do tamanho do desse processo.  
   
 

### 00:19:27

   
**Henrique Luiz Sousa:** E o Aurélio não gostou muito dessa ideia. Ele pediu pra gente mover, por mais que seja um control C, control V do do de um BFF pro outro, mas pra gente já mover para lá. Só que o time tá sinalizando que isso vai aumentar bastante a quantidade de tarefas que a gente tem para executar e coloca em risco a entrega dos dois componentes ainda em Q3. um risco bem bem grande. Eu diria que dificultaria bastante pra gente concluir até o fim de junho esse esse esse componente. E aí a gente começou a a conversar aqui, o Aurélio perguntou se a gente não poderia deixar a migração agora de lado e e se o componente se os componentes de renda e de endereço poderiam nascer já no local correto, mas eh eles têm dependências com documentoscopia, com o monorrepo de documentoscopia, né? Então, eh, por conta de compartilhar SDK e tem algumas delas de experiência e de e os pullings também que o que o projeto executa. Então, a gente tava batendo um papo sobre isso agora.  
**Gustavo Akira Uekita:** Exatamente que é  
**Guilherme Malinski:** Uma dúvida rapidinho.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Se eu migro só de documentoscopia,  
**Gustavo Akira Uekita:** Uhum.  
   
 

### 00:20:50

   
**Guilherme Malinski:** eu consigo resolver a pendência para liberar residência e  
**Gustavo Akira Uekita:** Eh,  
**Guilherme Malinski:** renda?  
**Gustavo Akira Uekita:** vamos lá. A,  
**Henrique Luiz Sousa:** Так.  
**Gustavo Akira Uekita:** a questão de migrar documentoscopia e a criação das telas de residência, telas de renda e residência eh não são bloqueantes na teoria. Eh, eh, uma coisa não tem, não bloqueia a outra. Por quê?  
**Luiz Morais:** fazer as duas coisas,  
**Gustavo Akira Uekita:** Porque Sim,  
**Luiz Morais:** eh, aumenta o tempo, entendeu?  
**Gustavo Akira Uekita:** sim.  
**Luiz Morais:** Não daria para fazer duas coisas rápido.  
**Gustavo Akira Uekita:** Mas, ah, com certeza, né? A gente diria atenção, dificultaria um pouco a questão de contexto, né? Mas elas não são bloqueados, tá?  
**Guilherme Malinski:** Essa aqui.  
**Gustavo Akira Uekita:** A gente pode, a gente pode fazer a criação das telas de renda e residência e a gente pode brigar a documentoscopia depois, por exemplo. Depende muito do jeito que a gente quer fazer as coisas. A gente teria que decidir o que que a gente quer fazer, quais são as nossas prioridades e como a gente vai fazer também é importante, porque na teoria a gente ainda não fez os spikes de cria eh de criação nem de datos tela de residência, nem de renda, né?  
   
 

### 00:21:56

   
**Gustavo Akira Uekita:** Então,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** a gente não sabe se a gente vai colocar isso dentro de eh tanto que isso era a discussão que a gente tava tendo agora, né? Se a gente vai fazer a criação das telas de residência e renda dentro de do mini app de documentoscopia, porque tecnicamente ainda eles são capturas de documentos. E esse é o conceito, né, da micro do mini app de documentoscopia. Ele é um mini app de captura de documentos. Eh, ou se a gente ia fazer componentes diferentes. Aí a gente tava ponderando, né, sobre os prós e prós e os contras, por exemplo, os prós de fazer a criação das telas dentro do mini app de documentoscopia é reaproveitar o que já existe, não ter duplicação de código, não ter duplicação de telas,  
**Henrique Luiz Sousa:** Eu  
**Gustavo Akira Uekita:** por exemplo, né? É  
**Luiz Morais:** Ou seja, tecnicamente é ruim.  
**Gustavo Akira Uekita:** outro.  
**Luiz Morais:** Aí faria algum algum sentido pro negócio a gente separar aqui, porque senão tecnicamente não há motivação,  
**Gustavo Akira Uekita:** Sim.  
**Luiz Morais:** pelo contrário, há  
**Henrique Luiz Sousa:** eu ainda não tô convencido de queamente é ruim essa separação.  
   
 

### 00:22:57

   
**Henrique Luiz Sousa:** Na verdade, eu queria ainda explorar um pouquinho mais com vocês,  
**Luiz Morais:** Yeah.  
**Henrique Luiz Sousa:** discutir um pouquinho melhor, mas não tá me parecendo ainda  
**Luiz Morais:** É, eu acho que é ruim devido a gente ter que repetir.  
**Henrique Luiz Sousa:** ruim.  
**Gustavo Akira Uekita:** อ  
**Luiz Morais:** Se a gente separar, a gente vai ter que criar toda a estrutura, os hooks, muitas, muitos, eh, JSs, muitos arquivos e componentes vão ficar repetidos nos dois lugares. Desde  
**Henrique Luiz Sousa:** Mas pera aí, eh,  
**Luiz Morais:** a  
**Henrique Luiz Sousa:** benefícios usa o nosso componente de ingestão. O que que ele tá replicando que a gente tem lá do lado deles que  
**Luiz Morais:** ele não replica nada porque ele basicamente abre espaço pra gente entrar e carregar. Só que a gente entrando com o nosso documento,  
**Gustavo Akira Uekita:** А  
**Luiz Morais:** nosso eh nosso MFE de documentoscopia, eh quando a gente vai colocar renda residência, algumas coisas do próprio MFE, elas podem e é recomendável que seja reaproveitável internamente entre o MFE. Eh, por exemplo, quando a gente vai carregar eh o o CERASA, o SDK do Serasa para uma ingestão de identidade, por exemplo, né? A gente usa Hooks, a gente usa uma série de arquivos JavaScript e até mesmo componentes eh eh que fazem eh que podem servir, podem fazer o mesmo para rede residência, entendeu?  
   
 

### 00:24:18

   
**Luiz Morais:** E ao separar, a gente não vai poder reaproveitar. a gente vai, vamos supor, tem 40 coisas que a gente vai ter que ter tanto num quanto no outro, por eles estarem em locais físicos diferentes.  
**Henrique Luiz Sousa:** Tá. Me dá um exemplo, por  
**Luiz Morais:** Eh,  
**Henrique Luiz Sousa:** favor.  
**Luiz Morais:** os hooks que carrega o componente, o SDK, por exemplo, o que faz o setup do SDK, o que faz o,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** né,  
**Henrique Luiz Sousa:** Ah, beleza. Isso.  
**Luiz Morais:** todos esses.  
**Henrique Luiz Sousa:** Cada um teria que fazer o seu setup.  
**Luiz Morais:** Eh, mas hoje hoje, por exemplo,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** temos três SDKs. Aí nós temos um só mini app. E a depender do SDK da captura que é escolhido pelo BEC, ele carrega um SDK diferente.  
**Henrique Luiz Sousa:** Mhm.  
**Luiz Morais:** Então esse R de resistência seria basicamente como um SDK diferente, aproveitaria toda a estrutura, a questão de setup, de inicializar e internamente teria arquivos diferentes para renderizar na tela, mas a forma de orquestrar tudo isso seria o mesmo entendeu? Então a gente teria que criar outra estrutura para orquestrar toda essa setup de SDC,  
   
 

### 00:25:13

   
**Henrique Luiz Sousa:** Aham.  
**Luiz Morais:** tudo isso daí.  
**Henrique Luiz Sousa:** Mas essa orquestração, ela não tá hoje dentro do componente de ingestão.  
**Gustavo Akira Uekita:** Sim, é o componente de injeção  
**Luiz Morais:** Sim,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** é  
**Henrique Luiz Sousa:** E a gente não pode ter a experiência separada de cada comprovante em um  
**Luiz Morais:** isso.  
**Gustavo Akira Uekita:** total.  
**Henrique Luiz Sousa:** em um app lá de fronte. E essas experiências utilizam o nosso MFE de  
**Luiz Morais:** Exeria o mesmo MF.  
**Henrique Luiz Sousa:** ingestão.  
**Gustavo Akira Uekita:** Tecnicamente eu entendi. Eles podem os mini os apps lá de widget seriam basicamente shells para chamar esse nosso MF.  
**Henrique Luiz Sousa:** Hum. Mas eles não,  
**Gustavo Akira Uekita:** Então,  
**Henrique Luiz Sousa:** eles teriam as telas de experiência,  
**Luiz Morais:** Não, separado.  
**Henrique Luiz Sousa:** né? É,  
**Luiz Morais:** Tá separado lá  
**Gustavo Akira Uekita:** se seria separado.  
**Henrique Luiz Sousa:** quer ver? É. Ô, ô, ô, Gui, você tem o o Gui ou Érica,  
**Luiz Morais:** não.  
**Guilherme Malinski:** Eu  
**Henrique Luiz Sousa:** vocês têm o Figma fácil aí do de uma das experiências, pode ser do de endereço ou ou do comprovante?  
   
 

### 00:26:11

   
**Henrique Luiz Sousa:** Aí acho que fica até mais fácil para  
**Luiz Morais:** Oh.  
**Guilherme Malinski:** eu tenho aqui aí, Eric, se tiver mais fácil você que você já tem na mão aí de que os seus fans  
**Erika Miwa Takahama:** Tá só carregando.  
**Guilherme Malinski:** beleza uma dúvida, galera, eh, e um esclarecimento, a gente não vai ter captura em tempo real do de renda e residência, vai ser o pil de documento. Então, não sei se isso que a gente conversou aqui, pode ser que vocês falaram de Minep,  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** que lá já tem toda a estrutura para inicializar uma captura, só que a gente não vai ter isso em rend residência de iniciar a captura. Vai ser eu coletar um documento, salvar ele em documents e fazer um upload lá por inestão, sabe?  
**Luiz Morais:** Aí não teria o que migrar,  
**Guilherme Malinski:** Não sei se  
**Luiz Morais:** então  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Eh, na teoria, na teoria,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** na verdade, iniciar,  
**Guilherme Malinski:** ó,  
**Gustavo Akira Uekita:** a gente tá falando tanto de orquestração, né? Porque a a questão é iniciar a captura.  
**Henrique Luiz Sousa:** É.  
**Guilherme Malinski:** tá,  
   
 

### 00:27:00

   
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** iniciar captura pode ser tanto via upload de arquivo que o cliente já tem lá no na  
**Guilherme Malinski:** entendi.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** na pessoa ou realmente capturar com a  
**Guilherme Malinski:** Ó,  
**Gustavo Akira Uekita:** câmera.  
**Guilherme Malinski:** hoje é assim a experiência, tá? Essa aqui é a tela inicial. Tem aqui o a introdução,  
**Gustavo Akira Uekita:** Uhum.  
**Guilherme Malinski:** né? regrinhas aqui. Ele clica em selecionar um arquivo ali embaixo.  
**Henrique Luiz Sousa:** Mhm.  
**Guilherme Malinski:** Ele seleciona. Aí pode passar. Ele acha o arquivo dele lá que ele quer enviar. Vai ter o loadinzinho ali, né, do documento ali embaixo carregando o upload.  
**Henrique Luiz Sousa:** Угу.  
**Guilherme Malinski:** Fez o upload. Vai ficar assim. Enviou. Acabou. Tchau. Obrigado. Obviamente tem a construção da regra na qual se eu rodeio o OCR, eu consegui ter a resposta do OCR no momento que eu fiz o envio, eu já tento mostrar uma telinha de erro para ele ali embaixo.  
   
 

### 00:27:37

   
**Henrique Luiz Sousa:** Угуm.  
**Guilherme Malinski:** Desce ali, por favor. Eric. Ah, identifiquei pelo OCR que ele me mandou uma conta de gás para comprovar a renda. Não pode. Já peguei ali,  
**Gustavo Akira Uekita:** Угу.  
**Guilherme Malinski:** já manda ele para cá. Ele volta pro fluxo lá para fazer de novo. p\*\*\*, mandou certinho, mas eu ainda tenho que analisar a fraude. A gente não impede o cliente de seguir na estrela, vai embora, tá  
**Henrique Luiz Sousa:** Uhum. Então,  
**Guilherme Malinski:** bom?  
**Henrique Luiz Sousa:** pensando em separação de contextos, a gente isolar domínios, não faz sentido que cada front end cuide da tenha a experiência, o o que é referente à aquela experiência separado. A gente tem um front end que vai ter aquela a primeira tela de introdução,  
**Gustavo Akira Uekita:** Так.  
**Henrique Luiz Sousa:** de captura do documento. Ele vai avançar, ele vai ter a tela de upload. Eh, aí eu entendo que ele vai ter que integrar com documents para chamar para fazer uma ingestão e tudo mais e e subir o  
**Gustavo Akira Uekita:** H, vamos pro outro lado.  
   
 

### 00:28:47

   
**Gustavo Akira Uekita:** Eh, o que seria o domínio,  
**Henrique Luiz Sousa:** arquivo.  
**Gustavo Akira Uekita:** né? Porque, por exemplo, aqui a gente tá considerando o domínio o tipo de documento. Eh, tem outra visão também que é verificar que a ingestão de documento é um domínio.  
**Henrique Luiz Sousa:** Mm.  
**Gustavo Akira Uekita:** A ingestão do documento é um domínio e a e a análise dele seria outro domínio, no caso, né?  
**Henrique Luiz Sousa:** documento seria um um domínio,  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** Aí já  
**Henrique Luiz Sousa:** E mas aí tem o comprovante de endereço que  
**Gustavo Akira Uekita:** estão  
**Henrique Luiz Sousa:** utiliza a ingestão de documento, que utiliza documents para armazenar, mas ele não necessariamente pode só precisar de documents ou de  
**Gustavo Akira Uekita:** eh  
**Henrique Luiz Sousa:** documentoscopia.  
**Gustavo Akira Uekita:** mas na verdade é o que que acontece estão ele é um domínio certo dentro de  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** tranche que já existe. Tanto que, tanto que é o que é onde a gente globaliza todo que questão de o que que entra lá de documento, etc. A gente também tem a questão de análise,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** que é document manager atualmente, que é o que centraliza todos os tipos de análise de documento.  
   
 

### 00:29:51

   
**Henrique Luiz Sousa:** M.  
**Gustavo Akira Uekita:** em si já seriam os domínios que a gente separou dentro de trash para fazer a parte de verificação de qualquer  
**Henrique Luiz Sousa:** Uhum. Então, mas aí vamos pensar agora se amanhã vem uma regra que,  
**Gustavo Akira Uekita:** documento.  
**Henrique Luiz Sousa:** sei lá, a o Gui quer receber um e-mail com o documento, com o comprovante de endereço que foi ingerido lá na aplicação, deveria ser documents o responsável por saber que é um comprovante de endereço e que agora tem que mandar um e-mail.  
**Gustavo Akira Uekita:** Ã, na teoria document sabe que o qual é o tipo  
**Henrique Luiz Sousa:** Documente sabe que um documento foi ingerido,  
**Gustavo Akira Uekita:** de  
**Henrique Luiz Sousa:** mas documento deveria ter essas regras. Documente deveria saber que auto quer que esse documento também seja tenha o upload no  
**Gustavo Akira Uekita:** per  
**Henrique Luiz Sousa:** MDO.  
**Gustavo Akira Uekita:** eh vamos por parte, na verdade document de trust,  
**Henrique Luiz Sousa:** Aham.  
**Gustavo Akira Uekita:** então trust o serviço Trush, né? Então,  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** em gestão de documentos é de Trush,  
**Henrique Luiz Sousa:** Tá bom.  
**Gustavo Akira Uekita:** documents, ele tem só ele só sabe que um documento foi salvo lá, ele não sabe, eles depois da ingestão.  
   
 

### 00:31:02

   
**Gustavo Akira Uekita:** Então,  
**Henrique Luiz Sousa:** Certo.  
**Gustavo Akira Uekita:** tecnicamente a comunicação é toda com trust. Trust que faz a parte de de orquestração, né, de verificação do tipo de de arquivo,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** tudo passa por tr, não é document que faz essas chicagens. Eh,  
**Henrique Luiz Sousa:** Tá.  
**Gustavo Akira Uekita:** segundo, se quiser fazer essa parte, seria poss, né, por causa que primeiro teria que verificar se o documento é válido ou não. Então, seria do própria,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** seria da própria BU essa responsabilidade, entre aspas,  
**Henrique Luiz Sousa:** Out do componente.  
**Gustavo Akira Uekita:** por causa que a gente em a gente emiria o evento de conclusão de  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** documentoscopia manager.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** a BU escutaria isso e se faria o prosseguimento desse tipo para para ela, né, no que sentido, né, ela continuaria o fluxo dela. Então, eh, nessa questão de enviar e-mail, etc., eu acho uma questão mais da BU do que nosso,  
**Henrique Luiz Sousa:** Tá  
**Gustavo Akira Uekita:** por causa eh, por causa que,  
   
 

### 00:31:59

   
**Henrique Luiz Sousa:** bom.  
**Gustavo Akira Uekita:** eh, seria mais do fluxo dela do que realmente de uma regra de negócio de trit, né? Regra de negócio de verificação de documento em si.  
**Henrique Luiz Sousa:** Tá bom. Tá. Eh, esse foi só um exemplo que eu queria tentar demonstrar que são duas coisas diferentes, o armazenamento de documento e o comprovante de de endereço os comprovantes em si, tá? Mas não não. Beleza, eu entendi seus sua linha de raciocínio também aquira.  
**Gustavo Akira Uekita:** Vamos pel as mãozinhas, Luiz.  
**Luiz Morais:** Ops. É isso, galera. Eu acho que primeiro a gente precisa ter fechar essa definição do domínio, eh, para ver se a gente vai trabalhar com domínio num nível mais alto, como biometria, documentoscopia, que é como me parece hoje, ou se a gente, eh, vai quebrar um pouco, por exemplo, documentos estruturados, como já tem hoje, o documento CS, ele ele trabalha mais com estruturado, se a gente vai criar outro domínio para documentos não estruturados, porque aí já faz sentido a gente ter um segundo widget para trabalhar com regras de documentos não estruturados e o domínio ser assim, pô, tipo de de documentos, né? Nesse sentido, a gente poderia guardar um wid novo.  
   
 

### 00:33:04

   
**Gustavo Akira Uekita:** Угуm.  
**Henrique Luiz Sousa:** Угуm.  
**Luiz Morais:** Eh, considerando que esse wid ia trabalhar com todos os tipos de documentos não estruturados, eh não sei, a gente poderia avaliar, mas não sei se faria sentido eh quebrar muito abaixo essa granularidade eh por tipo de documento, mas sim por grupo, né? documento não estruturado, criar um novo nesse sentido, a gente poderia sim criar renda de residência como novo, mas já estruturando ele como um de documento não estruturado, havendo futuramente outro tipo de documento não estruturado, acredito que faria sentido a gente seguir por essa linha separando entre os dois. E assim a gente tanto a resolver essa crise política aí, quanto o tempo de desenvolvimento seria bem mais rápido também, quanto a gente acabaria fazendo uma melhoria que tornaria nosso nossa nossa plataforma mais escalável, né? Que que vocês  
**Henrique Luiz Sousa:** Uhum. Boa.  
**Luiz Morais:** acham?  
**Henrique Luiz Sousa:** É, não é crise política, não. É mais alinhamento de conceitos mesmo entre nós.  
**Gustavo Akira Uekita:** Exato.  
**Luiz Morais:** Ne.  
**Henrique Luiz Sousa:** Mas tá, não. Beleza. Fala aí,  
**Guilherme Malinski:** É isso que eu queria falar. É isso, isso que o Luiz falou.  
   
 

### 00:34:09

   
**Guilherme Malinski:** Eh, dá paraa gente dividir em mini app de documento estruturado, que é documento de identidade.  
**Henrique Luiz Sousa:** Gu.  
**Guilherme Malinski:** Vai vir a certa também em algum momento para isso. A gente pode utilizar o mini de documentoscopia da certa para isso, mas para documento não estruturado não vai ser só renda e residência, vai vir matrícula, vai vir certidão de nascimento quando a gente migrar lá para home. Então, se a gente separa os dois componentes em documento estruturado, já temos um mini app para reaproveitar. documento não estruturado, a gente cria um do zero, faz essa migração bonitinha lá para monepo e os próximos que forem vir, renda estável, renda instável, matrícula, certidão de casamento, nascimento, outros documentos não estruturados, a gente utiliza a mesma interface do MinP de documento não estruturado que a gente criaria agora, já pensando que vão vir outros pela frente, entendeu? Então eu também acho que a linha do IS é a que eu mais concordo, até pra gente não gerar um blocker em cima de renda e residência, dado que não vai dar tempo de migrar os componentes de biometria e documentoscopia ainda nesse quarter por conta que a gente tem que migrar tudo também o BFF, não só lá o frontend, né?  
   
 

### 00:35:23

   
**Guilherme Malinski:** Então é é mais nessa linha aí.  
**Henrique Luiz Sousa:** Uhum.  
**Guilherme Malinski:** Não sei que você tem mais algum ponto.  
**Henrique Luiz Sousa:** Ô, ô, Gui, a questão é mais eh da forma que nós temos hoje, os dois os comprovantes de rend residência dependem da documentoscopia. Então, se a documentoscopia não está no no repositório novo, eles também não podem nascer lá. E e aí o exercício que eu que eu tava tentando fazer aqui de conceitos era exatamente pra  
**Luiz Morais:** Oh.  
**Henrique Luiz Sousa:** gente desvincular a ingestão da do componente para permitir que o  
**Luiz Morais:** Угу.  
**Henrique Luiz Sousa:** componente já nasça no lugar correto e utilize a ingestão. Mas eh entendi o ponto dos meninos também que eh vai ter código duplicado e tem essa questão ali de coisas que possa não ser tão viável. Mas fala aí, Thaago.  
**Thiago Lobo Da Silva:** Não, aí é só uma mais uma questão técnica. Hoje eh documents, ele persiste ou algum processamento ou ele é tudo conectado a trust para receber as respostas?  
**Guilherme Malinski:** M.  
**Gustavo Akira Uekita:** Ah, o que que acontece? Eh, atualmente na ingestão de documentos, a gente tem três passos, certo? O cliente vai lá, faz a ingestão, envia para Trust.  
   
 

### 00:36:42

   
**Gustavo Akira Uekita:** Trust pega esse documento, faz algumas verificações também de dependendo de qual o fornecedor é e manda para document. Document salva esse documento. O que que acontece? Se for pelo processo flow, ele vai fazer o OCR e o document salva esse OCR dentro do documento em si, tá bom? Então, dependendo do fluxo, ele salva sim alguns processamentos como OCR, etc. De acordo com o processo full, dependendo não, como documentos copia manager não salva documentos copia manager, a própria BU chama depois e ele fica tudo atrelado a trust dentro do documento ensino lá em documents não vai ter nada se a BU não fizer alguma coisa, né? Se não for lá mesmo e salvar,  
**Thiago Lobo Da Silva:** Beleza.  
**Gustavo Akira Uekita:** beleza?  
**Thiago Lobo Da Silva:** Uhum.  
**Luiz Morais:** Pronto. É sobre essa dependência que o o Henrique falou, eh, realmente, se a gente fosse considerar como domínio r de residência junto em domínio de documentoscopia, essa essa dependência pegaria. Mas a gente separando aí já a gente por outro aspecto,  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** porque essa dependência maior é mais de bec, é mais de API e API. E API não vai ser migrada, só vai ser migrada o que consome em API, que é fronte e BFF.  
   
 

### 00:38:01

   
**Luiz Morais:** Então se a gente separar em domínio diferente, basicamente o que é compartilhado entre os dois domínios não envolve zero monorrec, fica tudo no back, porque a gente não teria que lidar com essa dependência aí.  
**Gustavo Akira Uekita:** Sim,  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** certo.  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** Faz  
**Henrique Luiz Sousa:** Boa. Aí,  
**Gustavo Akira Uekita:** sentido.  
**Henrique Luiz Sousa:** pensando até na no pouco tempo que nós temos, eu sugeriria a gente deixar a a biometria pro fim, apesar que não tem,  
**Gustavo Akira Uekita:** Uhum.  
**Henrique Luiz Sousa:** a gente pode puxar o nesse nessa linha que o que o Luiz falou, a gente pode olhar pros componentes já, né?  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** É, então a talvez até a gente já trazer um dos componentes paraa frente e  
**Luiz Morais:** Isso.  
**Henrique Luiz Sousa:** olhar para document documentoscopia em seguida e depois biometria, sei  
**Luiz Morais:** Não. Agora um só um ponto.  
**Henrique Luiz Sousa:** lá.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** Eh, nessa linha seria bem tranquilo a gente fazer os novos componentes, porque os novos componentes ainda não tem BFF.  
**Gustavo Akira Uekita:** Sì.  
**Luiz Morais:** Se a gente biometria, o problema é que biometria tem um BFF que tá acoplado com documentoscopia,  
   
 

### 00:39:10

   
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** entendeu? E aí sim a gente teria que eh mexer no no BFF. A vantagem da gente criar esse novo edit com esse novo domínio é que a gente mexeria zero no BFF atual, ficaria do jeito que tá rodando lá. A gente criaria o BFF novo, o front novo, apontando para B e velha. Aí, aí seria bem tranquilo.  
**Thiago Lobo Da Silva:** Угуm.  
**Luiz Morais:** Biometria já vai entrar naquele outro ponto de ter que rep de ter que te mexer no BFF.  
**Gustavo Akira Uekita:** Uhum. É migrar, os migrares componentes é a parte mais complicada por causa que vai ter o BFF, vai ter mudança do que é hoje. Eh, a criação das telas novas seriam mais fácil por causa que como a gente como a gente tá falando de fazer  
**Henrique Luiz Sousa:** Угу.  
**Luiz Morais:** principal  
**Gustavo Akira Uekita:** outros quidets, né? Então seria uma criação, né? Não teria não teria que mudar nada que já existe, somente utilizar o que o backend que existe, né? já tá estável e o e fazer as coisas novas lá no fronte de customer regid  
**Luiz Morais:** é o BFF. pro BFF agora vai ser um caminho feliz.  
   
 

### 00:40:19

   
**Henrique Luiz Sousa:** Угу.  
**Guilherme Malinski:** Tô mutado. Tentei fazer aqui mais ou menos como ficaria, porque a gente já tem pronto as telas de residência,  
**Henrique Luiz Sousa:** M.  
**Guilherme Malinski:** como ficaria de renda estável. Eu vou falar com a Érica ali pra gente tentar ver lá, porque no geral vai ser a mesma estrutura de captura. mais mapear as regrinhas ali, a gente vai detalhar pro usuário para coletar o documento. E aí aqui tudo bem, é cop, a gente troca quando quiser, não tem problema. Aqui é rapidinho a gente alinha ali, já dá para passar. A instável é f\*\*\*, porque eu não sei como que auto vai fazer para pedir a tela, como que funciona a integração com o nosso componente hoje.  
**Gustavo Akira Uekita:** O que que acontece, gente? Vocês levaram em consideração o tipo de documento que a ABU pediu para ser para  
**Guilherme Malinski:** hoje.  
**Gustavo Akira Uekita:** ser capturado, certo? Por exemplo, se ela falar para mim que ela precisa que seja diferenciado tela de renda estável e render estável, a gente teria que criar um novo tipo de um novo tipo de documento em trust em trust em docum ou só em trust também pode ser, mas a gente teria que ter esse novo tipo de documento.  
   
 

### 00:41:43

   
**Gustavo Akira Uekita:** Aí a gente a gente diferenciaria no frontia mostrar tela instável e tela instável, sem problema. Mas daí a gente precisaria saber desse  
**Thiago Lobo Da Silva:** Так.  
**Guilherme Malinski:** Tá,  
**Gustavo Akira Uekita:** ponto  
**Guilherme Malinski:** eu acho que pode ser só em trusth,  
**Luiz Morais:** renderiza, renderiza algumas telas lá conforme o que vem da API.  
**Guilherme Malinski:** né?  
**Luiz Morais:** E então a gente pode renderizar eh conforme o tipo aí se for estável,  
**Gustavo Akira Uekita:** isso.  
**Luiz Morais:** estável, pode até mudar telas diferentes.  
**Guilherme Malinski:** Tá. Eh, eu acho que pode ser só em trusth,  
**Luiz Morais:** Tranquilo.  
**Guilherme Malinski:** não precisa ter isso em document, porque isso é uma regra de negócio, não se aplica em document, tá? E é que assim, lá eles vão coletar aí até pra gente poder fazer um brainstorm aqui depois para eu poder mapear o épico  
**Gustavo Akira Uekita:** Beleza.  
**Guilherme Malinski:** certinho.  
**Luiz Morais:** Mas eu acho que docum precisa no mínimo porque ele exige o tipo lá, né? Não precisa da regra lá, né?  
**Guilherme Malinski:** Ah, não precisa saber se é renda, mas não se é estável ou instável.  
**Gustavo Akira Uekita:** É, beleza.  
   
 

### 00:42:35

   
**Gustavo Akira Uekita:** Então, a gente diferencia em trust,  
**Guilherme Malinski:** Não,  
**Gustavo Akira Uekita:** não diferencia em document.  
**Henrique Luiz Sousa:** A diferenciação é só paraa experiência do usuário, né?  
**Guilherme Malinski:** isso que que vai rolar,  
**Luiz Morais:** M.  
**Gustavo Akira Uekita:** Beleza?  
**Guilherme Malinski:** tá teoricamente na minha cabeça. Era assim, lá em acquisition do lead, eles coletam a profissão do cliente. Então, se ele é autônomo, eu sei que ele tem uma renda estável, no qual ele me forma um lerite, um sei lá, alguma, esqueci os os negócios lá. Se ele não é autônomo, ele tem lá a profissão liberal, ele é autônomo, tem uns outros negócios lá, umas outras opções. Essas outras opções, vou falar do autônomo. Se ele é autônomo, ele tem que me falar qual que é a principal atividade. Uber, loja, sei lá, prestação de serviço, freelancer, de não sei o quê. Ele vai ter que me comprovar uma renda que é instável. Então muda um pouco o documento que eu posso aceitar dele que me comprove a sua renda.  
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** Motorista de ele pode me mandar o extrato da Uber.  
   
 

### 00:43:37

   
**Guilherme Malinski:** Se ele trabalha com iFood lá de entregador, ele pode me mandar o extrato de da do iFood do que ele tá recebendo. Se ele faz prestação de serviço, ele manda o extrato bancário dos últimos 30 dias. Então tem as regrinhas para instável que são diferentes da renda estável. Então é por isso que teria, já que agora, já que o o Gustavo ele falou que é a BU que fala o documento que ela quer validar, a gente não precisa nem conhecer a profissão desse cliente. Então, perfeito. Eu tava com medo disso que a gente a gente ia trazer regra de negócio para cá.  
**Luiz Morais:** Não.  
**Gustavo Akira Uekita:** Eu  
**Guilherme Malinski:** Não é isso que eu quero. A B fala, eu tenho pronto o produto. É isso. Então, beleza.  
**Luiz Morais:** Agora hoje tipo aceitos.  
**Guilherme Malinski:** Maravilha.  
**Luiz Morais:** A gente vai trabalhar com esse aceito ou vai mudar essa regra?  
**Gustavo Akira Uekita:** acho que manter essa regra, né? Porque, por  
**Guilherme Malinski:** Mantém, mantém.  
**Gustavo Akira Uekita:** exemplo,  
**Guilherme Malinski:** Tipo, ah, eu só paraa residência é água, isso, né?  
   
 

### 00:44:32

   
**Guilherme Malinski:** Água, luz, não sei o que,  
**Gustavo Akira Uekita:** sim.  
**Guilherme Malinski:** esse jeito. Beleza, para renda, a mesma coisa. A gente tem lá os tipos mapeados, tá?  
**Gustavo Akira Uekita:** Угуm.  
**Guilherme Malinski:** E se pelo OCR ele conseguir me devolver se é um olerite, se é isso, isso, isso e aquilo, perfeito. A gente segue assim, até porque na experiência que a Érica desenhou já tem isso também. Se for um dos tipos não mapeados que a gente recebe, ele dá uma tela de erro e pede um novo. Belê? Então tá de residência eu já tenho pronto, já tá. Acho que eu já até passei com vocês. Eu fiz um refinamento com o Luiz só. Não sei se o Thigo tava no dia, não lembro agora, mas eu fiz o refinamento, já tá gravado. Eu vou colocar aqui o link no nosso canal de tudo e do éepico também. Se precisar muito, a gente faz um novo refinamento de negócio com todo mundo, tá? passando pelas telas e do que a gente mapeou, mas em teoria já tá tudo refinado de residência para começar,  
   
 

### 00:45:17

   
**Gustavo Akira Uekita:** Угуm.  
**Luiz Morais:** Eh,  
**Guilherme Malinski:** tá?  
**Luiz Morais:** o que teve mais de diferente até para trazer esse ponto que é interessante aqui, eh, segue, pelo que eu vi, segue a mesma coisa do que fluxo que a gente tem hoje. O que tinha de mais diferente é essa regra aí que vocês estavam pensando e a gente no meio do nosso fluxo consultar uma política,  
**Guilherme Malinski:** Вот.  
**Luiz Morais:** né? E aí lá no no na reunião eu trouxe esse ponto que eles já passam os tipos aceitos. A gente então algum tipo de regra seria interessante ser tratado do lado deles ainda. Fora isso, não teve, pelo que eu lembro, não teve nada de diferente do que a gente já faz hoje, que é eh carregar o documento, enviar, analisar, tal.  
**Guilherme Malinski:** A política não seria do nosso lado, tá? Seria depois que eu finalizei a nossa experiência. Então aí aquele problema lá que você falou, Ludi, hoje a gente não aciona a política, não existe.  
**Luiz Morais:** da no caso assim de a gente receber os tipos aceitos sem ter que lidar com políticas,  
**Guilherme Malinski:** Beleza?  
**Luiz Morais:** com regras perfeito.  
**Guilherme Malinski:** Isso. Exatamente. Aí o a política vai ser sobre o retorno de validação de fraude  
   
 

### 00:46:25

   
**Gustavo Akira Uekita:** M.  
**Guilherme Malinski:** só. E aí não é do nosso domínio, é da Abu, tá? Mas aí eu vou finalizar essa de renda aqui. Eu vou pegar um mais um tempinho com a Érica ali, coitado, pra gente finalizar essas duas aqui de estável e instável e aí a gente já mapeia para criar. E aí eu vou tirar essa dúvida também se é instável tem que ficar comigo também, porque tá uma discussão lá em alta se isso devia ser de outro time ou do meu. Mas enfim, só para ver se tô na mesma página, tá? Hoje mesmo eu faço isso, já devo trazer essa semana um refinamentinho dessa de renda também. E o backoffice, que é o que eu tô finalizando ali com a Érica, tá? Esse daqui também a gente vai ter que fazer, tá? E aí eu também alinho que biometria,  
**Henrique Luiz Sousa:** Так.  
**Guilherme Malinski:** documentoscopia, migração de ela fica para um pouco depois.  
**Gustavo Akira Uekita:** O que  
**Guilherme Malinski:** Não vai ter os steppers lá que a galera quer que tem por conta de um direcionamento que que a gente tem que  
**Gustavo Akira Uekita:** é  
**Guilherme Malinski:** fazer tudo e não daria tempo.  
   
 

### 00:47:18

   
**Luiz Morais:** Mas vocês sabem que eles já estão puxando o nosso mini app lá no no monorrepo novo,  
**Guilherme Malinski:** Já já. Só que eles não têm o stepper,  
**Luiz Morais:** né?  
**Guilherme Malinski:** né? por conta que não tá no microfone change.  
**Luiz Morais:** E tem esse step aí,  
**Gustavo Akira Uekita:** É,  
**Luiz Morais:** mas eles já estão usando de alguma forma.  
**Guilherme Malinski:** Não, eles estão usando.  
**Gustavo Akira Uekita:** é,  
**Guilherme Malinski:** É,  
**Gustavo Akira Uekita:** é.  
**Guilherme Malinski:** eles usam.  
**Luiz Morais:** Isso agora  
**Gustavo Akira Uekita:** O stepper seria bom, mas não é vital.  
**Guilherme Malinski:** Não, lógico que não. Isso aí é tipo, você dá,  
**Luiz Morais:** Ah.  
**Guilherme Malinski:** tá dando aquela perfumada, né, pô, para ficar um pouco mais tipo óbvio que tem vários benefícios, né, migrando para lá, parametrização, fale, mas, pô,  
**Gustavo Akira Uekita:** Não era assim.  
**Guilherme Malinski:** de experiência eu não atrapalho em nada. Coleta, documento, valida igual. Tranquilo.  
**Gustavo Akira Uekita:** Угу.  
**Guilherme Malinski:** Vou vender esse peixe aí para nós, para nós ficar de boa, que isso daí a gente já entrega renda e residência.  
   
 

### 00:48:02

   
**Guilherme Malinski:** Se tudo der certo, aí eu já, enfim, se sobrar um esforço aqui, principalmente aqui nesse espaço aqui de paralelização, a gente vê da documentoscopia, tá? que é o que o Henrique comentou, a gente tentar trazer a documentoscopia da certa aqui também, que é um outro tipo de experiência também, mas aí a gente conversa depois  
**Henrique Luiz Sousa:** Eh,  
**Guilherme Malinski:** sobre  
**Henrique Luiz Sousa:** tá. A gente, ô, como próxima etapa, então, a gente precisa puxar o spike das telas, do de residência,  
**Guilherme Malinski:** isso.  
**Henrique Luiz Sousa:** tá? Tá. Aí eu iria sugerir então pra gente não parar o que tá o de de biometria por enquanto. Então o Luís segue tocando de biometria,  
**Guilherme Malinski:** Ja.  
**Henrique Luiz Sousa:** o Akira puxa o spike de residência e a gente segue com os dois em paralelo. O Fala aí,  
**Thiago Lobo Da Silva:** Eh,  
**Henrique Luiz Sousa:** Thaago  
**Thiago Lobo Da Silva:** a gente é bom refinar essa semana o o spike do orquestrador de documentoscopia e o do que o Akira fez.  
**Henrique Luiz Sousa:** da cota,  
**Gustavo Akira Uekita:** Qu  
**Henrique Luiz Sousa:** né?  
**Thiago Lobo Da Silva:** Isso tem esses dois caras pra gente refinar  
   
 

### 00:49:03

   
**Henrique Luiz Sousa:** Eh,  
**Thiago Lobo Da Silva:** aí.  
**Henrique Luiz Sousa:** é bom a gente refinar ele também.  
**Gustavo Akira Uekita:** S.  
**Guilherme Malinski:** É bom, Thaago,  
**Henrique Luiz Sousa:** Sim.  
**Guilherme Malinski:** porque daí a gente já tira do nosso colo tudo que precisa fazer da Único aqui e já deixa pronto para fazer um primeiro teste lá em consignado, tá? Eles têm até, acho que agora são s dias úteis paraa transúion resolver o problema da Único e a gente conseguir ligar. Então, se a gente já libera essa pendência do nosso lado, fica fácil de largar essa feature logo  
**Thiago Lobo Da Silva:** Tá,  
**Guilherme Malinski:** aqui.  
**Thiago Lobo Da Silva:** eu vou marcar 1 hora e meia aí pra gente volotar esses dois semana, então.  
**Guilherme Malinski:** Beleza, show de bola. Belê, galera.  
**Henrique Luiz Sousa:** Beleza,  
**Guilherme Malinski:** Vou pra outra lá. Tô um pouco atrasado aqui. Qualquer coisa a gente vai se falando ali.  
**Gustavo Akira Uekita:** Hum.  
**Guilherme Malinski:** Eu marco mais uma se precisar aqui. Да.  
**Henrique Luiz Sousa:** beleza.  
**Luiz Morais:** tá fechou a pergunta lá,  
**Henrique Luiz Sousa:** Так.  
**Gustavo Akira Uekita:** Beleza.  
   
 

### 00:49:50

   
**Luiz Morais:** né, se a gente vai criar já os componentes de residência no novo. Pelo que eh eu entendi aqui, a gente tá combinando que vai criar já no novo, né?  
**Gustavo Akira Uekita:** Isso a gente vai criar um não, só que não vai ser dois componentes, vai ser um só não estruturado, né? Que eu entendi.  
**Luiz Morais:** Mas pra pergunta dele, a resposta é sim, que o reidência já vai ser no novo  
**Gustavo Akira Uekita:** Sim.  
**Henrique Luiz Sousa:** É. A gente cria um É, boa. Beleza. E a gente, esse o componente a gente vai chamar de documento não estruturado ou vamos  
**Gustavo Akira Uekita:** captura é que comprovantes fica  
**Henrique Luiz Sousa:** chamar de comprovantes?  
**Gustavo Akira Uekita:** muito fechado,  
**Luiz Morais:** Pode ter,  
**Gustavo Akira Uekita:** né?  
**Henrique Luiz Sousa:** É.  
**Gustavo Akira Uekita:** Porque pode,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** Hum.  
**Gustavo Akira Uekita:** como o Gu falou, pode vir em certidão depois, etc.  
**Henrique Luiz Sousa:** Boa,  
**Gustavo Akira Uekita:** Não é comprovante.  
**Henrique Luiz Sousa:** boa.  
**Gustavo Akira Uekita:** Exatamente.  
**Henrique Luiz Sousa:** Uhum. Tá, tá bom.  
**Gustavo Akira Uekita:** Então é documentos não estruturados.  
   
 

### 00:50:48

   
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Boa.  
**Henrique Luiz Sousa:** Boa.  
**Gustavo Akira Uekita:** Beleza. Então pessoal, mais algum ponto?  
**Luiz Morais:** Fechou,  
**Henrique Luiz Sousa:** Por enquanto  
**Luiz Morais:** né?  
**Gustavo Akira Uekita:** Por enquanto não,  
**Henrique Luiz Sousa:** não.  
**Gustavo Akira Uekita:** gente. Mudamos mudamos bastante coisa. Vamos estabilizar. Ã, então eu vou parar o que eu tô fazendo atualmente,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** porque é uma tarefa bem grande, tá? Então não ia conseguir terminar.  
**Henrique Luiz Sousa:** A sua tarefa era no de biometria,  
**Gustavo Akira Uekita:** E do é bem,  
**Henrique Luiz Sousa:** né?  
**Gustavo Akira Uekita:** eu tava migrando da parte de I, que é bem grande até,  
**Henrique Luiz Sousa:** Uhum. Tá bom.  
**Gustavo Akira Uekita:** bem grande,  
**Henrique Luiz Sousa:** Você já tava avançado?  
**Gustavo Akira Uekita:** né? tava no começo,  
**Henrique Luiz Sousa:** Não.  
**Luiz Morais:** Так.  
**Gustavo Akira Uekita:** tava vendo todos os componentes, tava vendo que eu a parte que eu ia ter que separar,  
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** a parte que eu ia ter que colocar lá, porque é uma refutação bem grande.  
   
 

### 00:51:32

   
**Henrique Luiz Sousa:** Tá. Uhum. Tá bom.  
**Luiz Morais:** No meu caso, eu vou fazer V2 aqui do de da migração.  
**Henrique Luiz Sousa:** Beleza.  
**Luiz Morais:** No caso, seria a migração full, né,  
**Henrique Luiz Sousa:** É, é,  
**Luiz Morais:** Henrique?  
**Henrique Luiz Sousa:** já que a gente tirou um pouquinho a prioridade dele, vamos seguir com a migração full. Aí você já eh mapeia também o que que tem que migrar de BFF e a gente segue com segue dessa forma. Eh, tá até até a conclusão do spike. Hora que o Akira fechar o spike que ele vai tocar do da tela de de comprovante de endereço de residência, aí a gente analisa de novo o que se vale a pena a gente eh unir esforços nele, se a gente segue paralelizando  
**Luiz Morais:** Boa. Mas só mais um um outro conto,  
**Henrique Luiz Sousa:** ainda.  
**Gustavo Akira Uekita:** Ой.  
**Luiz Morais:** eh, migrar junto biometria e documentoscopia, dado que o custo maior é BFF,  
**Henrique Luiz Sousa:** Hum.  
**Luiz Morais:** o BFF já está junto,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** eh pode ser melhor,  
**Henrique Luiz Sousa:** Tá bom.  
**Luiz Morais:** eh embora o tempo vai ter um pouco mais de tempo.  
   
 

### 00:52:40

   
**Henrique Luiz Sousa:** Uhum.  
**Gustavo Akira Uekita:** pouquinho maior,  
**Luiz Morais:** Vocês ver alguma objeção nisso?  
**Gustavo Akira Uekita:** mas  
**Luiz Morais:** Acho que não. Melhor fazer logo o spike da migração junto. Já resolve tudo  
**Henrique Luiz Sousa:** Pode fazer jun, pode seguir junto também.  
**Gustavo Akira Uekita:** é, a gente vai ter que separar,  
**Henrique Luiz Sousa:** É,  
**Luiz Morais:** já.  
**Gustavo Akira Uekita:** vai ter que fazer tudo já,  
**Henrique Luiz Sousa:** é.  
**Gustavo Akira Uekita:** né? Então,  
**Henrique Luiz Sousa:** Mas aí nós teríamos o dentro do do MFE  
**Gustavo Akira Uekita:** melhor.  
**Henrique Luiz Sousa:** lá eh um um app para biometria e um app para documentoscopia e só  
**Luiz Morais:** Isso.  
**Henrique Luiz Sousa:** o BFF que estaria seria junto. É isso.  
**Luiz Morais:** PFF tem que quebrar.  
**Henrique Luiz Sousa:** Já seria separado também. Quebrado também.  
**Luiz Morais:** Quebrar, mas quebraria de uma vez.  
**Henrique Luiz Sousa:** Ah,  
**Luiz Morais:** O problema é de quebrar para levar pra biometria,  
**Henrique Luiz Sousa:** boa,  
**Luiz Morais:** ter que deixar o resto num canto, depois ter que lidar com esse  
**Gustavo Akira Uekita:** Quebrar de novo.  
**Henrique Luiz Sousa:** boa. Não, maravilha.  
   
 

### 00:53:22

   
**Henrique Luiz Sousa:** Eu acho que pode tocar os dois juntos, sim. Viu, Luiz, sem problemas. Beleza, boa. Eh, aí a a o Spike que tá com você, Thago, já tá fechado. Ainda tem falta mais algum ponto,  
**Thiago Lobo Da Silva:** É, mas só para refinar mesmo.  
**Henrique Luiz Sousa:** né? Só refinar.  
**Thiago Lobo Da Silva:** pontuar as tarefas.  
**Henrique Luiz Sousa:** Boa, cara. Já puxa para amanhã.  
**Thiago Lobo Da Silva:** Uhum. Vou a gente dar esse tempo amanhã com  
**Gustavo Akira Uekita:** Aí a gente Já a gente já refina os dois spikes que é um aí que tem o do  
**Thiago Lobo Da Silva:** todos.  
**Henrique Luiz Sousa:** Beleza.  
**Gustavo Akira Uekita:** Thiago,  
**Luiz Morais:** Isso.  
**Gustavo Akira Uekita:** tem o meu. Aí a gente já refina os dois.  
**Luiz Morais:** E com aquela incidente que teve de geometria do Serasa e tudo,  
**Henrique Luiz Sousa:** Uhum.  
**Luiz Morais:** o analgo tinha puxado e aí tava lado você tava de férias ainda. Ele tava falando:  
**Henrique Luiz Sousa:** M.  
**Luiz Morais:** "Poxa,  
**Gustavo Akira Uekita:** Eh,  
**Luiz Morais:** com essa essas questões do CASA a cobrança vai ser maior pra gente criar essa contingência". Aí só  
   
 

### 00:54:15

   
**Henrique Luiz Sousa:** Uhum. É, mas a contingência ela ela é importante na cota,  
**Luiz Morais:** frisando  
**Henrique Luiz Sousa:** né, que você diz.  
**Luiz Morais:** isso. No caso de biometria tá pronto,  
**Henrique Luiz Sousa:** É.  
**Luiz Morais:** né? É só liberarem a única que a gente libera.  
**Henrique Luiz Sousa:** Hum. É.  
**Luiz Morais:** Tô só repassando caso o pessoal bata nessa tecla de documentoscopia, porque depois que ele falou isso teve outro de documentoscopia, então eles podem essa questão de redundância,  
**Henrique Luiz Sousa:** Uhum. É,  
**Luiz Morais:** né?  
**Henrique Luiz Sousa:** esse esse aí é era importante entrar também, mas ele acabou ficando para trás aí.  
**Luiz Morais:** Pois agora tá  
**Henrique Luiz Sousa:** Mas tá, eh, não, não tem problema, a gente faz ele logo em seguida, né? O da cota também, eh, é bom a gente ter essa limitação sistêmica, mas a gente consegue conviver com isso por um tempo, né, monitorando.  
**Luiz Morais:** Isso até manualmente dá pra gente fazer  
**Gustavo Akira Uekita:** Mas não é monitor parar  
**Henrique Luiz Sousa:** Uhum. Boa.  
**Gustavo Akira Uekita:** também.  
**Henrique Luiz Sousa:** Não, beleza. Acho que acho que é isso, então, pessoal. Aí, eh, manda só mandar,  
**Thiago Lobo Da Silva:** Ja.  
**Henrique Luiz Sousa:** eu vou mandar lá na trad que o do Aurélio lá um um resumo do que a gente da forma que a gente vai seguir e aí a gente já pode, vocês podem ir focando aí nas atividades, eu eu atualizo lá,  
**Luiz Morais:** О.  
**Thiago Lobo Da Silva:** Beleza,  
**Henrique Luiz Sousa:** beleza? Valeu, gente.  
**Thiago Lobo Da Silva:** valeu,  
**Gustavo Akira Uekita:** Pal J  
**Erika Miwa Takahama:** Valeu,  
**Henrique Luiz Sousa:** Valeu.  
**Erika Miwa Takahama:** pessoal.  
**Henrique Luiz Sousa:** Tchau.  
   
 

### A transcrição foi encerrada após 00:55:44

  

*Esta transcrição editável foi gerada por computador e pode conter erros. As pessoas também podem alterar o texto depois que ele for cr
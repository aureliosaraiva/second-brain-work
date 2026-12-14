# **ð Las notas**  

 oct 1, 2026

## **Visão das operações agenticas (AgentOps)**

Invitado [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Andre Zandona](mailto:andre.zandona@creditas.com) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Maria Moreira](mailto:maria.moreira@creditas.com) [Renato Gonçalves](mailto:renato.goncalves@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com) [~~Sergio Furio~~](mailto:sergio@creditas.com) [~~Danilo Chicale~~](mailto:danilo.chicale@creditas.com) [~~Felipe Dias~~](mailto:felipe.dias@creditas.com)

Archivos adjuntos [Visão das operações agenticas (AgentOps)](https://calendar.google.com/calendar/event?eid=MnRwZDE5ZXZjdGFhNXVyZGlqdWdhMHMwN2QgcmljYXJkby5mb3JjYW5vQGNyZWRpdGFzLmNvbQ)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?usp=drive_web&tab=t.blwb4od2xmh6) 

  
  

### **Resumen**

Revisión del modelo operativo y discusión sobre integración con análisis de observabilidad.  
  
**Modelo operativo de cliente**  
Presentación del modelo operativo enfocado en la jornada del cliente y capas tecnológicas.  
  
**Actividades operativas y transbordo**  
Detalle de actividades operativas y discusión sobre la gestión del transbordo humano.  
  
**Observabilidad técnica y requerimientos**  
Discusión sobre la necesidad de visibilidad de métricas técnicas y mapeo de requerimientos.

  
  

### **Decisiones**

## **Requiere más debate**

  - **Evaluación de arquitectura de herramientas** Se dejó pendiente de definición, a partir de los requerimientos funcionales y técnicos, si se utilizará una herramienta integrada o herramientas separadas para observabilidad y transbordo.

  

## **Acordada**

  - **Estructura operativa en tres bloques paralelos** Se acordó estructurar las operaciones de la jornada del cliente en tres bloques paralelos (adquisición, estado de portafolio y backoffice) con una plataforma técnica transversal.
  - **Enfoque operativo exclusivo en la jornada del cliente** Se estableció priorizar y enfocar inicialmente las operaciones en los tres bloques de la jornada del cliente, excluyendo provisionalmente áreas administrativas e internas.
  - **Separación de responsabilidades técnicas y de negocio** Se acordó separar claramente las responsabilidades operativas entre fallas técnicas (ingeniería) y de negocio, manteniendo visibilidad informativa cruzada de las métricas.

  
  

### **Próximos pasos**

  - \[Maria Moreira\] Definir requisitos funcionales: Identificar los requerimientos de negocio para las actividades de observabilidad, trasbordo, mejora continua y mantenimiento de sistemas.
  - \[Maria Moreira\] Definir requisitos técnicos: Especificar las necesidades técnicas de plataforma para las actividades de observabilidad, trasbordo, mejora continua y mantenimiento de sistemas.

  
  

### **Detalles**

  - **Modelo Operativo de la Jornada del Cliente y Capas Tecnológicas**: Ricardo Forcano Garcia presenta el modelo operativo enfocado en la jornada del cliente, el cual se divide en tres operaciones en paralelo y bloques de sistemas: adquisición de nuevos usuarios o usuarios recurrentes, estado de portfolio que abarca el ciclo de vida del cliente (como cross-sell, cobranza, recupero y CX), y backoffice para dar soporte a ambas operaciones mediante tareas automatizadas o código determinístico ([00:02:07](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.30mdm9uqd80s)). Adicionalmente, se cuenta con una capa técnica transversal de plataforma e ingeniería (como ITS y SecOps) que da soporte a las operaciones de negocio manteniendo capacidades base idénticas ([00:05:24](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.yx6wy2kcmj86)).
  - **Integración de Marketing y Estandarización de Agentes**: Andre Zandona plantea la preocupación de si áreas como marketing se acoplarían a la adquisición y si la herramienta sería lo suficientemente flexible para crecer y absorber nuevas áreas en el futuro. Ricardo Forcano Garcia responde que marketing opera de forma separada actualmente, pero podría integrarse o considerarse un cuarto sistema idéntico si se decide posteriormente ([00:07:48](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.d4nj12ti17hv)). Thiago Goncalves y Maria Moreira argumentan que la clave para permitir que la plataforma nazca "plug and play" radica en la estandarización de la creación de agentes y de los datos enviados por las personas, estableciendo criterios claros para quienes deseen integrarse ([00:09:01](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.t7q9uxbhqf89)).
  - **Alcance del Ámbito de los Agentes en la Jornada del Cliente**: Renato Zannon consulta si el alcance de los agentes abarca interacciones conversacionales con clientes o tareas internas más amplias. Ricardo Forcano Garcia aclara que se enfoca estrictamente en la jornada del cliente, dividida en adquisición, estado de portfolio y backoffice, excluyendo temporalmente otras áreas de Acreditas como desarrollo de software o finanzas, aunque a futuro se podrían automatizar operaciones adicionales como "funding" ([00:10:33](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.ag3og8fta70)). Renato Zannon señala que no todos los agentes tienen contacto directo con el cliente y menciona la necesidad de integrar plataformas de comunicación como WhatsApp, Meta y Twilio en la capa técnica ([00:11:54](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.w8wnqpo3b2uy)) ([00:14:28](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.xqy5l0wnck81)).
  - **Actividades Operativas y Gestión del Transbordo**: Ricardo Forcano Garcia detalla cuatro actividades operativas en los bloques de negocio: observabilidad de negocio supervisada por un rol N1, transbordo para casos que el agente no puede resolver, mejora continua del rendimiento y continuidad del sistema ([00:15:30](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.bnldspasd0y4)). Thiago Goncalves plantea dudas sobre el nivel de autonomía de la persona para realizar pruebas A/B de prompts en la plataforma y sobre si la interfaz de transbordo debe replicar herramientas existentes o usar soluciones externas como Zendesk o Twilio Flex ([00:18:05](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.62t7ocvq4c5x)). Ricardo Forcano Garcia, Maria Moreira y Renato Zannon discuten que el transbordo debe minimizar la intervención humana directa, utilizando una interfaz o "API humana" para dar contexto o aprobar acciones al agente, y advierten sobre no reconstruir herramientas que ya funcionan bien en el mercado, enfocando los esfuerzos en reducir el volumen de transbordos futuros ([00:20:12](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.yd4qn4folb97)).
  - **Observabilidad Técnica y Mapeo de Requerimientos**: Renato Zannon y Andre Zandona discuten la necesidad de que la herramienta de negocio incluya visibilidad de métricas técnicas (como caídas de conversión por fallas de actualización o infraestructura en Amazon Web Services) para lograr diagnósticos rápidos. Ricardo Forcano Garcia aclara que, aunque la observabilidad de negocio puede mostrar métricas técnicas de forma informativa, la responsabilidad de resolver fallas técnicas recae en el equipo de ingeniería, mientras que las de negocio corresponden a operaciones ([00:25:24](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.xzwfmj15mdn)) ([00:28:09](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.8am1i2bmfxx5)). Para cerrar la reunión, Ricardo Forcano Garcia propone como siguientes pasos tomar las cuatro actividades para definir los requerimientos funcionales de negocio y los requerimientos técnicos de plataforma —coordinado por Maria Moreira— con el fin de decidir si se implementa una única herramienta o varias herramientas integradas ([00:30:44](https://docs.google.com/document/d/1_ble1xZUexJnQSKC9kGVCksaq-RsRGn3Ih474CSmxg8/edit?ouid=108913238464406425154#heading=h.ase1xtncrwao)).

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=yrKS4N2QIT0Opz0haZH9DxIVOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.****  
***

# **ð Transcripción***  
*

 oct 1, 2026

## **Visão das operações agenticas (AgentOps) - Transcripción**

### **00:00:04**

  

**Marcos Masuchi:** Aurelio,

**Aurelio Saraiva:** Mas tu

**Marcos Masuchi:** tudo bem? Listo. Chal.

**Thiago Goncalves:** Será que seria legal? Deixa eu ver se ele consegue entrar.

**Aurelio Saraiva:** Ah. Ah, vale, pela forte de

**Thiago Goncalves:** Așa.

**Aurelio Saraiva:** de contas da WS, sabe? Acho que é, acho que a gente tem que organizar e dizer que isso aí é, cara, só vai sair desse jeito, senão a gente vai ficar fazer

**Thiago Goncalves:** Vamos ficar mais 10 vamos conseguir,

**Aurelio Saraiva:** poadinha,

**Thiago Goncalves:** entendeu?

**Aurelio Saraiva:** não é?

**Thiago Goncalves:** Tem que aproveitar agora.

**Aurelio Saraiva:** Sim, sim.

**Ricardo Forcano Garcia:** Buenas tarde.

**Aurelio Saraiva:** Cal

**Thiago Goncalves:** Ricardo tudo bem.

**Ricardo Forcano Garcia:** Todo bien por aquí.

**Maria Moreira:** Oi, pessoal. Boa tarde,

**Marcos Masuchi:** T

**Ricardo Forcano Garcia:** Buena tarde, María. Teníamos algunas personas más por ahí, ¿no? A ver, ZandonaSan básicamente eso, ¿no? Okay,

**Thiago Goncalves:** o

**Ricardo Forcano Garcia:** esperamos un minutiño. Comenzamos. Voy a compartir a tela con anota.

**Thiago Goncalves:** o pedido coloquei agora no convite, então acho que precisamos esperar se va conseguir entrar

  
  

### **00:02:07**

  

**Ricardo Forcano Garcia:** Okay. Yes.

**Thiago Goncalves:** esto gráfico. Aqui também conta para ele. Modero de baganço o ahor, né?

**Ricardo Forcano Garcia:** Sí, entado. Vamos, vamos. No, Sandonasta ahí con la cámara fesada más eh vamosla. No, la idea era más comentar a SC porque Osio me comentó que no no podría,

**Thiago Goncalves:** H

**Ricardo Forcano Garcia:** está viallando hoy mañá, má como ya teníamos marcada esta reunión, pensé aproveitar un poco, ¿no? contado, eh Bueno, entiendo que vos tiver una oportunidad de ver un poco eh o documento eh o tema principalo que voy a ampliar un poco aquí, disculp un segundo. O tema principalo que este, ¿no? Que antes de falar de plataformas, tecnologías, etcétera, ¿cuál es o modelo de opera? No, o que estamos falando que desde o punto de vista do que ver conornada do cliente,

**Andre Zandona:** Yeah.

**Ricardo Forcano Garcia:** no temos tres operaes eh que están relacionadas, ¿no? Inevitablemente más que también son un poco como blocos diferentes, ¿no? Por un lado tenemos o mundo de Aquisisao eh o mundo del estado portfolio, que es una conversa inclusive más grande que ya vemos las últimas semanas, ¿no?

  
  

### **00:03:54**

  

**Ricardo Forcano Garcia:** una mejor forma de separar las cosas de lo que teníamos antes, que por un tenemos un objetivo que es adquirir clientes y eso puede ser nuevos clientes, first long nuevos clientes o puede ser returning que incluye usuarios a base de register users eh etcétera, ¿no? Más eh una un objetivo que es incorporar nuevos clientes a base de clientes de acreditas. Ese es un bloco. Otro bloco e sobre esa base de clientes de acredit traballar, ¿no? Traballar incluías cosas incluye eh topi, crossell, reestructura cobranza, retomada, CX, etcétera, ¿no? Todo ciclo de engaallamiento con o o a peso que ya cliente de acréditas, ¿no? esos dos blocos y un poco que estamos traballando con con Renato, con Zandona,con Camila, trayendo eso aquí eh tenemos estos dos blocos de sistemas que van a estar traballando en paralelo, ¿no? Y luego tenemos o bloco de backoffice, que verdad da soporte a ambos dos otros blocos, ¿no?, de acquisado y estado de portfolio más que de una natureza diferente porque ya no está focado en la conversa con los clientes, sino en secusado de tarefas concretas que tienen que ver más con automatiso a veces con código determinístico, etcétera, ¿no?

  
  

### **00:05:24**

  

**Ricardo Forcano Garcia:** Temos esas tres operaciones rando en paralelo que verdad son como un asensado natural squats que tenemos ahora de sales collections e back office más o conceito más grande, más amplo, etcétera, ¿no? esas operas idénticas estarían rodando en paralelo y luego temos una opera técnica que ver con la plataforma tecnológica que da soporte todo eso que es transversal no que está en la base eh das operaes en paralelo,

**Thiago Goncalves:** M.

**Ricardo Forcano Garcia:** No. que tiene que ver con todo que estamos construyendo dentro de platform con aperasado de ITS, secops, etcétera, ¿no? Que que a casiña azul aquí, ¿no? Ent por un lado tenemos este bloco incluindo esta parte operasiso, este bloco incluindo esta parte operasado de gesto portfólio, este bloco operasado de backofice, ¿no? Y luego temos o bloco de ingeniería, ¿no? Esta parte de aquí o que quiere ser es que esta es una misma plataforma para las tres operases más luego cada operas o se uso de esa plataforma en paralelo,

**Renato Zannon:** Yeah.

**Ricardo Forcano Garcia:** ¿no? Eh, más desde el punto de vista de capacidades a misma.

  
  

### **00:06:45**

  

**Ricardo Forcano Garcia:** Por ejemplo, a plataforma base va a ser la misma más o uso va a ser diferente probablemente aquí en Adquisiso que aquí en backofice, ¿no? Porque la natureza da perasa no día a día va a ser diferente, ¿no? Que hasta aquí hasta aquí estamos todos alineados, ¿no? No sé si alguien algún comentario visado diferente.

**Marcos Masuchi:** Eu Ricardo,

**Ricardo Forcano Garcia:** Sí.

**Marcos Masuchi:** rapidinho, eu ten um comentário tático, o que a gente pode falar depois, tá? Para não roubar muito tempo, mas eu imagino que grande parte dessas funções que hoje aparecem como agent ou n1, por exemplo, eles são feitos meio que dentro da factor de alguma forma, né?

**Ricardo Forcano Garcia:** Sí, no entré en ese detalle ainda más. Sí, sí, exacto.

**Marcos Masuchi:** Sim,

**Ricardo Forcano Garcia:** En dosis.

**Marcos Masuchi:** até por isso que eu tô falando gente discutir agora, mas só para um ponto que fique pensando

**Ricardo Forcano Garcia:** Sí, sí. Iba a comentar a continuado sobre os papis das persoas más que ver con tarefas que ya están aconteendo en factory en parte al menos No.

  
  

### **00:07:48**

  

**Andre Zandona:** Boa comentar sobre primeira linha, né? Eu fico pensando sobre evolues e agentes que estão hoje dentro dessas três factores, né? Vou viajar un poco aquí, por exemplo, marketing. Entendo que marketing se acoplaria ali en aquisión, né? Eh, en algú momento, eh, acho que a precisa ter esse cuidado de de ferramenta moldável o suficiente para depois que a gente conseguir crescer, né, em termos de áreas como, por exemplo, marketing, eh, a gente conseguir dentro plataforma absorver iso tamb penso así ou não, a gente vai limitar aquí

**Ricardo Forcano Garcia:** Sí. A ver, marketing oye es una área separada, es una opera separada, oye, organizacionalmente eso puede mudar o no futuro,

**Andre Zandona:** Sí.

**Ricardo Forcano Garcia:** ¿no? O dependiendo de eso, desde el punto de vista de sistema idéntico, sería un cuarto sistema idéntico que hay gente podría tener aquí,

**Thiago Goncalves:** H

**Ricardo Forcano Garcia:** ¿no? Que está traballando en la parte de top of funnel, ¿no? O podría estar integrado si la gente en algún momento decide integrar marketing. seado todo en un único bloco, ¿no?

  
  

### **00:09:01**

  

**Andre Zandona:** É,

**Ricardo Forcano Garcia:** Más ahora mismo está separado como área e como operasado, ¿no?

**Andre Zandona:** sí, só penso nessa questão de como iso deve acontecer no futuro, a gente se limitar a esas três frentes aqui, né? De dear amarrado a ponto de conseguir agregar novas áreas depois, né? S.

**Ricardo Forcano Garcia:** H. Ok.

**Thiago Goncalves:** visão aquí en rela a ponto e eu acho que a gente desenvolvendo a plataforma resolver tros pode resolver qualquer outro caso depois porque o que ser mais importante para iso acontecer vai ser na padronização da cria dos agentes, seja ela por uma plataforma interna, seja ela por uma plataforma externa. Eh,

**Aurelio Saraiva:** Sí.

**Thiago Goncalves:** quando a gente conseguir finalizar etapa de padronização dos das informações que as pessoas enviar dos eventos e afins, qualquer agente, de certa maneira a gente conseguir monitorar de maneira mais simples dentro da jobs. Então,

**Ricardo Forcano Garcia:** Hm.

**Thiago Goncalves:** na minha visão essa base fundacional de padronización que vai fazer com que a

**Aurelio Saraiva:** Большо

**Thiago Goncalves:** gente consiga ser plugin playendo provisions.

**Maria Moreira:** Eu ia fazer o mesmo comentário do acho que a plataforma nasce plugin play, mas você cria requisitos para que quem vai construir agentes obedeam e siga um padrão para eles se plugar sabe assim como que tem que ter critérios do lado de que critérios de quem vai querer se plugar Got me.

  
  

### **00:10:33**

  

**Ricardo Forcano Garcia:** Perfecto.

**Renato Zannon:** Ricardo, un pouqu atrasado, se trató no asunto no comeo, mas essa visão você enxerga sendo especializada para gentes que trabalham de modo conversacional con cliente ou algo un poco má abrangente queo

**Ricardo Forcano Garcia:** No, aquí estamos abarcando o que tiene que ver con ayornada cliente, ¿no? Luego tenemos otros ámbitos dentro de acreditas que son diferentes, software development, finance, otro tipo de cosas, ¿no? Aquí o que tiene que ver con la jornada de cliente, ¿no? Dividimos o mundo por un lado entre adquisis que adquisiso de clientes o que no es cliente convertir en cliente y eso puede ser clientes completamente novos o puede ser returning de usuarios registrados, ¿no? Luego tenemos estado portfolio que hay estado los que ya son clientes, ¿no? Y eso incluye todo ciclo de vida cliente, ¿no? Topi, crossell, CX, cobranza, retomada, reestructura etcétera, ¿no? Y luego back office que está dando soporte ambas ambas operases, ¿no? Temos esas tres operases que podemos separar bastante bien y que son también como evolución natural squatses, ¿no?

  
  

### **00:11:54**

  

**Ricardo Forcano Garcia:** sales, mudando algo más amplo queis de collection. CX mudando algo más amplio que o que hay gente ya ve llamando y estado portfólio. Estamos trabajando un poco en ese modelo, no solo a nivel en general Evafis, ¿no? Y luego o que es transversal, horizontal a todo a camada técnica, ¿no? Que se basa en ella y plataformas conecta con ATS, Scops, un poco operas de ingeniería que da soporte operas de negocio, ¿no? Ok.

**Renato Zannon:** Perfeito.

**Ricardo Forcano Garcia:** sentado.

**Renato Zannon:** Mas nem nem todos t contato direto com o cliente,

**Ricardo Forcano Garcia:** Sí.

**Renato Zannon:** perdão. Nem todos t contato direto com o cliente necesariamente, certo? ou todos aqui, a princípio, pensando aquí no cenário de agentes especialistas ou ou casos de automaes internas que

**Ricardo Forcano Garcia:** Sí,

**Renato Zannon:** sirv cliente baseados em agente, só para enxergar o escopo aqui. Yeah.

**Ricardo Forcano Garcia:** sí. Por ejemplo, en la parte de backoffice podemos tener que realmente no no conectan directamente con el cliente, traballan on the back, ¿no?

  
  

### **00:12:57**

  

**Ricardo Forcano Garcia:** Eh, en los otros ámbitos, típicamente adquisiciado estado de portfolio si van a ser hay conversaciones falando con cliente. haber algún esado también a iso, Vamos.

**Maria Moreira:** Acho que só para dar un pouco de conceitos, não, a gente geralmente trabalha reas que agregam valor na jornada e que administrativa, a parte executiva. Então, por exemplo, finance, people, legal, essas coisas assim do tipo. Teoricamente deveria ser o fórum, objetivo inicial, mas o que agrega valor na jornada do cliente, tanto para concessito quanto para manutenflio, deveri ser as prioridades. o que no impede no futuro, mas ao que só para quebrar focos assim de intencionalidad

**Ricardo Forcano Garcia:** Sí, no, a futuro, a futuro vamos a poder otras operaciones idénticas, inclusive do negocio, por ejemplo, aparte de funding, parte de funding puede ser que ahora un poco difícil de ver por toda complexidade que temos de relacionamiento con los fondos que cada uno es diferente, imaginemos a longo plazo podemos tener la capacidad de automatizar eso conentes, etcétera. podría ser otra opera que forma parte negocio mismo, no people, no e legal o otras cosas, no más ahora mismo estamos focando en lo que propiamente hay nada cliente, que son estas tres estos tres blocos, No.

  
  

### **00:14:28**

  

**Renato Zannon:** Bom, comentário mega rápido só para explicar o porqu da minha dúvida que porque iso implica na interface que esses agentes tem com o mundo, né? Então, agente conversacional que poder falar no WhatsApp, por exemplo. Então, a a plataforma tem que levar isso em conta de alguma forma também, juntar com a plataforma de comunicação,

**Ricardo Forcano Garcia:** Claro,

**Renato Zannon:** etc. Yeah.

**Ricardo Forcano Garcia:** claro. Exacto, exacto. Eso dentro da camada técnica tenemos que incluir eso, ¿no? Conexado con con Tuilio, con Meta. con con los canales interesado con el cliente. Exacto. Sí, sí. Aquí hasta aquí está claro, ¿no? Luego tenemos bueno a camada técnica no va a entrar ahora un tema más de inenería, ¿no? Como llevamos un modelo sre para este tipo de operaso que da soporte a operaes idénticas de negocio, ¿no? As tres operaes ya falamos delas que están bastante claras, ¿no? O que interesante e tal vez esta parte de aquí, ¿no?

  
  

### **00:15:30**

  

**Ricardo Forcano Garcia:** que temos por un lado dentro do que ha operasado de cada uno de estos tres blocos eh tenemos como cuatro tipos de actividades, ¿no? Rodando una primera que a observabilidad de negocio, ¿no? ese esa labor de monitoramento das métricas sabe do negocio volumen conversado, trasbordo fidado cliente desvíos, etcétera. Eh, casi en tiempo real, ¿no? Intradiario cada ciertos minutos y ahí tenemos un un rol, una persoa que un supervisor N1, ¿no? El que está ollando operasado todo tiempo vendo esas métricas, vendo alertas,

**Aurelio Saraiva:** Ir

**Ricardo Forcano Garcia:** etcétera, no es resolvendo alertas o incidentes. capacidades, ¿no? Si no tenemos un N2 detrás, ¿no? Es es una actividad. Luego tenemos otra eh diferente que hay estado trasbordo, ¿no? Que atende aquellos casos no que o hayente no tenga capacidad de defesar eh o caso con o cliente, ¿no? Ahora hablamos un poco de de ISO que eso acontece en tiempo real otro perfil diferente, o consultor de trasbordo e o perfil que más parecido a que o consultor de vendas o de colección oye, ¿no?

  
  

### **00:16:46**

  

**Ricardo Forcano Garcia:** Aunque también muda o perfil o papel, etcétera, ¿no? Luego tenemos aquí un caso concreto. Aquí ya he comenzado a tener alguna dúbida de si estos dos papeis son dois actividades o una dos papeis o uno más. Eh, aparentemente eh podrían ser dois porque uno tiene que ver más con una actividad diaria, ¿no? De de de val engineer, ¿no?, que está continuamente facendo esa balas da operaso no desde punto de vista de observabilidad de que opera, no sino desde punto de vista de eval una bolasada continua performance de que de qué casos están fallando, cómo aprendemos de esos casos, cómo melloramos esos casos, etcétera. Y luego ya teníamos lo que es propiamente continua de sistema que tiene una cadencia más semanal que ya ir creando ese backlock de mudanzas arquitectura idéntica, os proms, os skills, os conectores, os modelos que usamos todo ese traballo que la verdad es traballo principal que venendo en Factory, ¿no? A longo dos meses, ¿no? testar. aprender, iterar arquitecturas, uso de modelos, etcétera, ¿no?

  
  

### **00:18:05**

  

**Ricardo Forcano Garcia:** Son estas cuatro actividades que podríamos, no sé si agrupar o no, las dos últimas dentro de un mismo blogo, No.

**Thiago Goncalves:** Ricardo, duas dúvidas que para mim ao que impacta bastante no que no backlog do Chops ou no papel da Jops na minha visão aqui se discordar pode ficar super à vontade bom a primeira justamente nessa parte de melhoria contínua, seja ela junto com a curadoria ou eh minha visão que é a gente quer que essas o agente envenire aí nessa pessoa que necessariamente ser poa técnica iso através da plataforma a capacidade que a plataforma a capacidade deer altera de pront conseguir promover uma un teste AB ou algo do tipo via plataforma que hoje temos mecanismoo quo acaba sendo o time un poco má técnic tirando o mudan de pronto, que são coisas mais simples, dá para se fazer. Então aí a gente precisa pensar qual vai ser a alada, né? que nível esas pessoas v ter autonomia deer pequenas mudanas e afin a plataforma para un ponto relevante y outro sobre a gestão do transbordo eh a gestão do transbordo para mim a min dvida a plataforma vai ter que abarcar també a interface seja só um uma interface que replicando a tu ali dentro que abarcar tamb processos de atendimento igual a ferramenta da T Flex e AFS ou eh essa parte de de fato respondendo o cliente, isso vai ficar como responsabilidade mesmo das plataformas que a gente tem.

  
  

### **00:20:12**

  

**Ricardo Forcano Garcia:** Sí. No sé si entendid o comentario pregunta e o primero concordo no o de un negocio operas de negocio debería ter capacid deer mudanzas a tercerto punto en los promptes es skores, etcétera. Si a mudanza ya enve una mudanza más grande de arquitectura,

**Thiago Goncalves:** O

**Ricardo Forcano Garcia:** etcétera, va a tener que traballar con técnico de ingeniería, ¿no? logo estado de trasbordo ese un poco o tema de abiso, ¿no? Que o trasbordo avisado que estuvimos conversando con con Sandoná, con con Renato con Dezanas, ¿no? sobre conceito de trasbordo. que concepto es tratar de medida posible manter o oente responsable de todo proceso en tuén, ¿no? Eso quiere decir que o envolvemento de humano que ser o mínimo posible. Eso quiere ser que si humano puede eso aprobar, aprobar ya está que si humano puede dar apoyo, dar más contexto, más información o acceso a ferramentas aente sin ter contacto directo con cliente mayor eh más llegado puntos puede ser que humano que intervenir directamente en la conversa más eso sería ya los casos a minimizar, ¿no?

  
  

### **00:21:39**

  

**Ricardo Forcano Garcia:** Desde ese punto de vista lo que precisamos es una ferramenta que permita primero de todo esa comunica entre o consultores oyente, ¿no? Que hay un poco ese concepto de API humana,

**Thiago Goncalves:** Hm.

**Ricardo Forcano Garcia:** ¿no? Que se llama una API que es un humano que está dando input adicional aente para tratar de cesar ese caso, ¿no? Esa es la primera comunica más. Luego vamos a precisar también la casuística de que humano, inclusive por motivación regulatoria eh pueda precisar entrar directamente en la conversa con con cliente, ¿no? Ent esas casuísticas sí idealmente eh deberían estar plataforma. Aquí de nuevo es una dúvida, ¿no? Vamos a tener una única ferramenta para observabilidad de estado de trasbordo, curadoría, aprendizado. O puede ser dos ferramentas, una para observabilidad de incluso curadoridad de aprendizado, otra para lo que es propiamente o trasbordo. Yo paso que como hipótesis podría estar todo ahí, ¿no? las tres cosas más un tema también a decidir,

**Andre Zandona:** Maria Renato V falar sobre tema frente

  
  

### **00:22:59**

  

**Maria Moreira:** Ah.

**Andre Zandona:** ponto concordo sobre primeiro ponto tenvida tamb segundo ponto se tem que ser mesma ferramenta duas separadas ao que o consultor acesso aquí enfim fica un pouco dvida hoje separado y funciona

**Ricardo Forcano Garcia:** Hoy es separado. Sí, exacto. Es que a funcionalidad es diferente, ¿no?

**Andre Zandona:** Eh

**Ricardo Forcano Garcia:** Funcionalidad es diferente.

**Maria Moreira:** He.

**Ricardo Forcano Garcia:** Otra cosa, eh, que probablemente para consultor de trasbordo os va a ser útil ter visibilidad de parte de observabilidades. E viceversa que para o supervisor N1 pues ser útil también ter visibilidad de cómo está evoluindo trasbordo ese día, ¿no? No sé si hay como ferramentas que se integran en una tela que se puede mudar de vis de una visada a otra avisado, algún conceito de ese tipo, No.

**Maria Moreira:** É o que eu entendo, a gente só tem que ter cuidado para não sair construindo. No. ferramentas que já existem e que no mercado funciono bem. Então, por exemplo, não é replicar o manto flex, mas às vezes integrar e como que você abre camin fácil para conseguir com nível de produtividade rápido para outra plataforma.

  
  

### **00:24:13**

  

**Maria Moreira:** Acho que o principal ponto é como a gente evolui para que no futuro tenha menos transbordo em que hoje o principal ponto de transbordo eu recebo e continuo até o fim. Mas a gente deveria evoluir para eu escalo pro humano, pego a opinião dele e continuo como a gente. A partir do momento que eu fao isso, o foco da plataforma de ser mo nessa experiência. E o que levo de resultado contexto pro humano para que depois consiga conversar com a gente, interagir. Então, porque agora o nosso nível de transbordo ainda é alto, mas com o tempo, a medida que a gente vai incrementando e avanando nas factories, n frentes, vai ser reduzido, então deveria ser pequeno, né? Então, pra gente colocar fôlego ou energia onde não precisa.

**Renato Zannon:** Meu comentário um pouco nessa linha só de tratando ali principalmente da primeira linha que vejo que tem bastante convergcia com a frente de observabilidade de foundation em que a gente justamente tentando subir o nível de abstração das métricas que a gente acompanhando para sairem só de métricas técnicas e d uma visibilidade a nível de de sucesso do ponto de vista de negócio da da operação também.

  
  

### **00:25:24**

  

**Renato Zannon:** Aí tem uma discuss a princípio estava direcionado para engenharia, certo? e e com propósito mais de opera enxergo que o Tooling tem muito

**Thiago Goncalves:** Sí.

**Renato Zannon:** de de overlap aquí. E aí eu até acho que é importante a gente não tentar reconstruir porque é algo complexo de de construir

**Ricardo Forcano Garcia:** Sí,

**Renato Zannon:** do zero.

**Ricardo Forcano Garcia:** sí, exacto. Euo que ti que ser único. Certo que as persoas de as persoas de inenería si pueden ter certa visilidad métricas de negocio mayor y as persoas de negocio si pueden ter certa visiladas métricas técnicas mayor más al mismo tiempo a responsabilidade que estar bien separada no que si hay una falla técnica es responsabilidad de inenería, o sea, una falla de negocio es responsabilidad para negocio, ¿no? un poco que tenemos que combinar, No.

**Andre Zandona:** como responsabilidad concordo total. Eh, o que trazer só foi que o ponto que troue ali no SLEX, eh, se esas cuatro atividades ou se a parte de observabilidade técnica también no deveria entrar aquí. E por que que trago?

  
  

### **00:26:34**

  

**Andre Zandona:** Eh, ese mo, a gente teve una queda de convers de uma ferramenta que foi sobreposta atualización que a gente fez,

**Thiago Goncalves:** M.

**Andre Zandona:** ficou sem, a gente retomou, enfim, tudo certo, mas acab acontecendo falha de uma una queda de convers un um Yeah. fal, enfim, num processo técnico que acab acontecendo y que trouxe ali no slack como a que tocando isso ter toda esa vis conseguir energaroo para poder tomar as melhores decisões, senón parece que fica meio mi e consegue enxergar

**Ricardo Forcano Garcia:** Sí, sí, pero eso que punto de nuevo eh medida que ferramenta de negocio pues a incluir cierta visibilidad de esas métricas técnicas moror porque así automático que entenden que está aconteendo

**Andre Zandona:** Sí,

**Ricardo Forcano Garcia:** eso un tema de ter informas ya importante.

**Andre Zandona:** sí, sí. No es el alterar.

**Ricardo Forcano Garcia:** importante va a ser que o time de inería de ITOs de SEOPS estén ollando esas métricas también puedan actuar sobre a causa resolver rápido, ¿no? De facto oye así,

**Andre Zandona:** Sí.

**Ricardo Forcano Garcia:** ¿no? Oye, si si tenemos un problema de una incidencia en AWS en infra o que sea o en comunicas networking, etctera o negocio no visibilidad de que está aconteendo.

  
  

### **00:28:09**

  

**Ricardo Forcano Garcia:** más o time de intinería entra en tiempo real a resolver y puede tener esa conversa con un negocio para explicar, etcétera. Más de nuevo efectos de información o visibilidad, perfecto. Luego a responsabilidad está separada en dos planos,

**Thiago Goncalves:** Hai

**Ricardo Forcano Garcia:** ¿no?

**Andre Zandona:** Perfecto. Como se ho no modelo antigo converso, né? Aí eu vou ver p\*\*\* o absenteísmo do meu time put será que o time faltando hoje é meio que ol conversão e a primeira coisa que vejo é a min saúde sistmicoudo certo tem alguma coisa falhando talando paraas análises

**Ricardo Forcano Garcia:** H. No, inclusive porque esa camada técnica es transversal, es horizontal a tudo, ¿no? Si tenemos una falla técnica es posible que esté afectando a todas operas o es en paralelo en un momento dado o lo importante es que inería detecte rápido resolva rápido sies desde autonegocio tambén detectan entenden lo que está aconteendo. Fantástico más eso un tema informativo porque ves no puedencer nada para resolvero ten que esperar a que de ingeniería resolva.

**Maria Moreira:** Acho que só pulando aquí a frente do Andre Zandonatambém parecida com a sua hoje em dia na gestão aqui, porque a gente precisa ter diagnósticos rápidos, né?

  
  

### **00:29:34**

  

**Maria Moreira:** E muitas vezes a performance do agente, foi uma fonte externa que comeou a ficar indisponível alguma coisa do tipo. Então acho que a provocação é conseguir ter esses alertas, esses diagnósticos centralizado aquí, mas necessariamente a solu de forma aprofundada tem que ser aquí, tem que raara camada de sustentabilidade técnica, né? Mas o negócio tem que conversar métrica técnica com métrica de negócio.

**Andre Zandona:** Sí.

**Maria Moreira:** Amén.

**Andre Zandona:** É mais uma dúvida.

**Aurelio Saraiva:** Eh

**Ricardo Forcano Garcia:** Perfecto. Lo único,

**Andre Zandona:** Hoje na escuela.

**Ricardo Forcano Garcia:** vamos, perdonar, eh, disculpen que vamos, vamos a tener que ir cesando, porque son casi a 7. Te hago, voy a hacer un comentario para cesar.

**Thiago Goncalves:** rápido. opinião barra visão aqui que esse gestão do transbordo e na minha opinião não deveria falar com o cliente final, ele deveria sempre falar com os agentes, tentar resolver se não conseg resolver transborga para humano, mas que dentro da operação tradicional e

**Ricardo Forcano Garcia:** No, no, no, no va a teras tradicional.

**Thiago Goncalves:** dentro da ferramenta vai ser a mesma pessoa pode estar aqui dentro da operação, mas esse gestor do transpor para mim e a pessoa que fala com cliente diferentes

  
  

### **00:30:44**

  

**Ricardo Forcano Garcia:** No más es que no vamos a es que a casuística de o consultor de trasbordo falando con cliente debería ser mínima, debería ser tan pequena que no va a teras que se dedican a eso porque estarían todo tiempo sin traballo o consultor de trasgordo. entendo eh que estaría veces aprobando cosas aosentes, a veces dando input adicional aosentes o acceso a ferramentas adicional aentes e veces en lo peor deos casos eh falando directamente con con o cliente más eso debería ser moito pequeño menos de un 1% dos casos no da para ter probablemente una persoa eh facendo soiso no

**Thiago Goncalves:** No.

**Ricardo Forcano Garcia:** más un tema complexo a Pequeña sugerencia es primero combinado que aparte de observabilidad negocio puede incluir cierta observabilidad técnica a nivel informativo no más no responsabilidad de eso que deñenería su herencia para seguir sería tomar estas cuatro actividades para cada una de las serasera de definir dos requisitos de operaso no que precisa o do negocio en la parte de observabilidad, en la parte de trasbordo, ¿no? ¿Cuáles son los requerimientos funcionares de negocio?

  
  

### **00:32:09**

  

**Ricardo Forcano Garcia:** Eh, partendo de esos requerimientos funcionales, cuáles son los requerimientos técnicos eh a nivel de ferramenta y plataforma. estado viendo eso eh en detalle podemos terminar tomando de si una única ferramenta, son ferramentas, una para trasbordo, otra para resto o si la parte de mayoría continua está separada porque eso es una cadencia semanal diferente o está integrada con entenden un poco, ¿no? Son tenemos algunas dúbidas ahí ainda, aso más aso que a la mayor forma de irendo criterio fesando esas dúbidas de ese yeito,

**Thiago Goncalves:** No.

**Ricardo Forcano Garcia:** ¿no? tomar las cuatro actividades, concretar requerimientos funcionares de negocio, concretar requerimientos técnicos e ver desde el punto de vista energía de sistemas de plataforma, ¿cuál es mejor forma de crear eso? No, todo integrado en dos ferramentas diferentes, etcétera, ¿no? Claro, si si osan, continuamos trabajando un poco en esa direa ahí, María pues lídera, coordina un poco este traballo. Okay, perfecto. Eh, obrigado. Seguiremos falando.

**Thiago Goncalves:** O

**Renato Gonçalves:** What?

**Marcos Masuchi:** Vale,

**Ricardo Forcano Garcia:** Co?

**Ricardo Forcano Garcia's Presentation:** M.

  
  

### **La transcripción finalizó después de 00:33:31**

  

*Esta transcripción editable se generó por computadora y puede contener errores. Los usuarios también pueden cambiar el texto después de que se 
# **ð Las notas**  

 oct 13, 2026

## **Comitê Engineering Leadership**

Invitado [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Nubia Basso](mailto:nubia.basso@creditas.com)

Archivos adjuntos [Comitê Engineering Leadership](https://calendar.google.com/calendar/event?eid=MTRmYzJnMzZwNzV1aWdsdW1pcDNmdXM1aTFfMjAyNjEwMTNUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?usp=drive_web&tab=t.nxsny0ouqn5e) 

  
  

### **Resumen**

Revisión de arquitectura contextual y seguimiento de seguros y conversión mediante estrategias definidas.  
  
**Arquitectura de Memoria Contextual**  
Propuesta de capa superior para agilizar servicios conversacionales y unificar la vista del cliente.  
  
**Contrato y Seguros Compass**  
Firma de contrato pendiente del visto bueno jurídico mientras las máquinas están listas.  
  
**Estrategia de Conversión**  
Enfoque total en mejorar la tasa de conversión durante las próximas semanas.

  
  

### **Decisiones**

## **Requiere más debate**

  - **Evaluación de la capa de memoria contextual** Se aplazó para el siguiente comité definir la arquitectura y la herramienta para la memoria contextual de los agentes.

  

## **Acordada**

  - **Establecimiento de fecha límite en seguros** Se acordó fijar una fecha de conclusión del proyecto de seguros para que los retrasos del equipo jurídico reduzcan el tiempo de trabajo.
  - **Consolidación de métricas para revisión mensual** Se acordó utilizar los números actualizados en la presentación mensual de fin de mes para evitar duplicar materiales y preservar el tiempo del equipo de producto.

  
  

### **Próximos pasos**

  - \[Ricardo Forcano Garcia\] Crear documento informativo: Elaborar un documento de dos páginas que detalle el estado actual de las fuentes de datos fundacionales y proponga una estructura para la memoria contextual.
  - \[Ricardo Forcano Garcia\] Investigar mercado: Investigar cómo otras compañías del mercado han implementado arquitecturas de memoria contextual para agentes conversacionales.
  - \[El grupo\] Discutir memoria contextual: Debatir las soluciones de memoria contextual, el equilibrio en el volumen de datos y las herramientas necesarias durante 10 minutos en la próxima reunión del comité.
  - \[Ricardo Forcano Garcia\] Iniciar seguimiento arquitectura: Establecer una mecánica de seguimiento semanal para la arquitectura de Auto Equity con el fin de identificar y resolver retrasos.
  - \[Eduardo Maçan\] Capacitar consultores: Comunicar a Renato la necesidad de capacitar a los consultores sobre las nuevas funcionalidades desarrolladas que actualmente no están siendo utilizadas correctamente.
  - \[Eduardo Maçan\] Consolidar datos MF: Consolidar los datos actuales y el material necesario para la reunión de fin de mes, limitando las distracciones para el equipo de producto.

  
  

### **Detalles**

  - **Arquitectura de Memoria Contextual y Capas Fundacionales**: Ricardo Forcano Garcia expuso que la base del trabajo se compone de tres elementos principales: componentes de plataforma, motores y la plataforma de datos de clientes. Se discutió el problema de que, al atender a un cliente, se necesita cargar datos rápidamente para crear un contexto inicial eficiente, por lo que Ricardo Forcano Garcia propuso crear una capa superior a la fundacional que contenga un conjunto mínimo de datos suficientes para iniciar la conversación con agilidad. El consenso fue que se requiere una herramienta diseñada específicamente para servicios conversacionales que gestione la latencia, especialmente considerando futuras interacciones por voz ([00:02:57](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.vduk0x8w7248)).
  - **Centralización de Eventos y Dominios Relevantes**: Ricardo Forcano Garcia planteó la idea de revisar cómo otras compañías del mercado, como Sierra, han resuelto este tipo de arquitecturas conversacionales. Thiago Goncalves señaló como problema central que, en el universo tradicional, nunca se ha tenido una visión centralizada de los eventos e información relevante para el proceso de atención, operando con visiones fragmentadas incluso en productos como segment ([00:04:29](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.h44kv6y10k9n)). Se acordó que es necesario definir una arquitectura completa que evolucione de manera constante y permita controlar la calidad de la información a nivel de negocio ([00:05:56](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.z08xusmv6md)).
  - **Estructura del Estado de Portfolio y Creación de Documento Resumen**: Ricardo Forcano Garcia indicó que la nueva capa de memoria contextual funcionará como un proyecto en desarrollo versión 1.0, abarcando también el estado de portfolio gestionado por Renato Zannon, el cual incluye actividades con clientes activos como ventas cruzadas, cobranzas y atención, diferenciándose de la adquisición de nuevos clientes manejada por marketing ([00:07:20](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.7qdfj6l37mib)). Para avanzar, Ricardo Forcano Garcia propuso estructurar un documento de dos páginas: la primera dedicada al estado del arte de las fuentes de datos fundacionales y la segunda centrada en la memoria contextual y su investigación en el mercado ([00:08:41](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.9e4km7qivk88)).
  - **Unificación de la Vista del Cliente y Retos de la Memoria Contextual**: Ricardo Forcano Garcia aclaró que, a diferencia de los componentes y motores que operan con funciones fragmentadas, la nueva memoria contextual busca proveer una vista única y completa del cliente conectando todos los datos relevantes en un repositorio único ([00:11:06](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.eewf5zsvsaa5)). Se plantearon dos preguntas centrales a resolver por el equipo: cómo equilibrar una memoria suficientemente pequeña para garantizar agilidad y baja latencia en voz, pero a la vez suficientemente grande para aportar contexto relevante, y qué herramienta utilizar para dicha memoria contextual ([00:12:20](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.e42l06zh6k28)).
  - **Modelos Transacionales y Experiencias de Otras Compañías**: Aurelio Saraiva compartió un enlace sobre un proyecto que llamó la atención de Sérgio, el cual utiliza información de manera innovadora basada en modelos transacionales propios entrenados con datos transaccionales de los clientes, similar al enfoque de grandes bancos que emplean transformadores con datos acumulados de transacciones ([00:13:33](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.s667blasqqtl)). Sin embargo, Ricardo Forcano Garcia concluyó que este tipo de modelo transacional no tiene sentido para su caso actual debido a que el volumen de transacciones de la compañía es considerablemente menor en comparación con el sector bancario ([00:15:07](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.hquoaqaty5fa)).
  - **Mecánica de Seguimiento Semanal para Arquitecturas de Seguros y Auto Equity**: Ricardo Forcano Garcia propuso establecer una mecánica de seguimiento semanal, realizándola una vez por semana tanto para la arquitectura de seguros como para auto equity, con el fin de identificar retrasos oportunamente y accionar con rapidez ([00:16:24](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.af32mdpkfo5p)). El problema identificado es que sin un seguimiento cercano pueden ocurrir retrasos, a pesar de contar con un mapa de ruta claro vinculado a la funcionalidad del portal de operaciones para que las personas consultoras alcancen las tasas de rendimiento de conversión deseadas ([00:17:31](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.nnqe6ut6cikd)).
  - **Estado Actual del Contrato de Seguros con Compass**: Eduardo Maçan informó sobre el seguimiento de la firma del contrato con Compass, indicando que el viernes pasado enviaron las últimas consideraciones legales y que este lunes a las 8:30 de la mañana el equipo de Compass confirmó estar listo para firmar a la espera del visto bueno jurídico. A pesar de que el contacto comercial acompañante saldrá de Compass, Eduardo Maçan señaló que esto no debería retrasar el proceso al estar en manos del departamento jurídico, aunque Ricardo Forcano Garcia sugirió fijar una fecha de término de proyecto para evitar pérdidas de tiempo si ocurren retrasos legales ([00:18:40](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.82hznr720sk1)). Adicionalmente, Eduardo Maçan confirmó que las máquinas están listas para enviarse a los colaboradores de Compass tan pronto se firme el contrato ([00:19:48](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.4qo862o2c8w3)).
  - **Avances y Brechas de Conversión en Auto Equity**: En cuanto a auto equity, Ricardo Forcano Garcia consultó sobre el plazo estimado de tres a cuatro semanas, generando un debate sobre la persistencia de dicho cronograma ([00:19:48](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.4qo862o2c8w3)). Eduardo Maçan presentó datos preliminares consolidados que muestran una tasa actual de 45% frente a un objetivo de 6.9%, evidenciando una brecha que el equipo está trabajando en refinar mediante apuestas y funcionalidades mapeadas para el mes de octubre ([00:20:55](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.sgd6n27xup6n)).
  - **Análisis sobre el Conocimiento y Capacitación de las Personas Consultoras**: Eduardo Maçan planteó que, al revisar los casos límite y funcionalidades distribuidas, se identificó que muchas herramientas están disponibles para que el personal consultor actúe, surgiendo la duda de si falta algún incentivo económico como comisiones de la arquitectura antigua ([00:22:40](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.ptrpd4y81d5e)). Frente a esto, Ricardo Forcano Garcia formuló la hipótesis de que el problema no es de incentivos sino de conocimiento, debido a que las personas consultoras han operado durante años de una forma determinada y requieren capacitación para dominar la nueva herramienta. Eduardo Maçan respaldó que este riesgo de adopción por falta de familiaridad con el nuevo funcionamiento ya había sido discutido en reuniones previas ([00:24:02](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.ofcwgec31izd)).
  - **Priorización de la Tasa de Conversión sobre el Volumen y Enfoque del Equipo**: Eduardo Maçan mencionó discusiones recurrentes sobre la necesidad de subir el volumen de operaciones. No obstante, Ricardo Forcano Garcia sentenció que el volumen es un asunto totalmente secundario que podrá resolverse en diciembre en un solo día una vez alcanzada la tasa de conversión objetivo ([00:25:24](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.nns7hqqb1qa6)). El consenso final establecido por Ricardo Forcano Garcia fue mantener foco total durante las siguientes semanas en desarrollar, impactar y mejorar la tasa de conversión, evitando distraer al equipo de producto con análisis excesivos y números móviles ([00:26:36](https://docs.google.com/document/d/1s8MYqFSCDz2YC5CNvNX3DO2fIDVTgm-ZT9W6wNZY5_U/edit?ouid=108913238464406425154#heading=h.assdegj3yl9g)).

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_5bXzKQfylMIhSXc?confid=ixxORUiWpsP0ZhqxJ4XfDxITOBEQAjIGCIoCIAAYBQg&detailLevel=standard&hasImages=False&entryPoint=footerMain&isGoogler=False&lang=es-US) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.****  
***

# **ð Transcripción***  
*

 oct 13, 2026

## **Comitê Engineering Leadership - Transcripción**

### **00:00:01**

  

**Ana Lucia:** Gente grav nada.

**Ricardo Forcano Garcia:** Ah,

**Thiago Goncalves:** acho,

**Ricardo Forcano Garcia:** ahí está más fase un resumo en

**Thiago Goncalves:** eu acho que eu tô gravando. Bueno,

**Ricardo Forcano Garcia:** español lo único temos os componentes de plataforma que además eran dados dos dos clientes. Eso es una cosa que temos. Luego tenemos eh os motores que precisamos llamar cuando queremos eh ofertar algo a un cliente, ¿no? E luego tenemos a CDP, que ese conjunto de registro de eventos que también precisamos ser eh no por los de má porque de de detonan algunas que tienen que ser ejecutadas de dependiendo tipo de evento, etcétera. base para o traballo dos eh en lo que está a baso de todo son esas tres cosas, ¿no? Componentes de plataforma, motores, SDP, ¿no? Caso que estamos falando es cuando oyente de o cliente te que acordar, ¿no? como está eh Nalú, eh precisamos eh cargar eh algunos de esos dados, no no todos, no no hay gente no puede crear ese contexto inicial que tiene que ser bien rápido como Nalúfalo, eh extrayendo informas a dos componentes de plataforma directamente o o facendo llamados a motores, ainda no te he sentido, eh, o puede ser que inclusive en HDP porque te demasi Ada informo, etcétera, ¿no?

  
  

### **00:01:37**

  

**Ricardo Forcano Garcia:** Ha intuiso e que precisamos crear una camada por acima de esa parte más fundacional que son los componentes, los motores epada por acima que es ese conyunto de dados mínimos que que tiene que ser pequeño para que hay gente pueda traer rápido y comenzar a conversar con el cliente rápido más que ser suficiente para dar o contexto eh básico de

**Aurelio Saraiva:** Ok.

**Ricardo Forcano Garcia:** partida conversa, ¿no? y que luego ya conforme a conversa con cliente avanza progresa no tempo, puede ser queente precisa facer llamados ya a motores para facer una oferta determinística o puede ser que precise llamar un un API de un componente de la plataforma para extraer unos dados específicos o puede ser que llame a SDP por algún motivo, ¿no? más ese subsed inicial de contexto mínimo más suficiente para iniciar a conversar parecería que que una camada por asima más simple que que os componentes os motores o no que sería ese que podríamos dar forma con ese concepto de lineado tempo, ¿no? No sé, no sé realmente hasta qué punto que ser una alineado tempo, ¿no?

  
  

### **00:02:57**

  

**Ricardo Forcano Garcia:** Eso es una dúvida también más

**Thiago Goncalves:** Eh, de contextual memory. Então é a memória contextual no momento que eu tô fazendo aquele pendant desculpa, tá com uma furadeira aqui.

**Ricardo Forcano Garcia:** no sé si vos concordan con eso. Una primera conclusión sería segment no es a ferramenta que precisamos ter para eso segment una fonte de dados para eso mismoito que pueden ser os componentes os motores, etcétera, no más precisamos pensar en otra ferramenta que está pensada específicamente para dar servicio a los de conversacionales. Eh, por tanto unas características como faló también, ¿no?, de laten sea de o que hay gente precisa hacer para una conversa con cliente, inclusive pensando que vamos a hacer conversas en voice, ¿no? De voz. tema de latencia va a ser bien importante, ¿no? En la parte de vos que vamos a precisar las próximas semanas, ¿no? Y tenemos ese equilibrio, ¿no? Eh, subset de información contextual mínima para poder facer con agilidade más suficiente para dar contexto aente e no sé si baseado en una línea de tiempo de cliente o no como estructurar eso esa memoria contextual.

  
  

### **00:04:29**

  

**Ricardo Forcano Garcia:** Más de nuevo este tipo de conversas, yo siempre teño a misma sensa que esto o mundo ya resolvió mundo ya resolvió isto porque est seguro que tenemos compañías que están operando hoy con este tipo de arquitectura, ¿no? Comenzando por sierra, de cagón, ese tipo de compañías están dando eso a los clientes, ¿no? Y luego inclusive otras compañías por sí mismas, ¿no? No sé si deberíamos dar unaada a cómo esto fue resolvido por otras compañías,

**Thiago Goncalves:** Eu acho que sim, uma boa provoca trazer um comentário un pouco nessa linha, tá car? Ah, eu acho que acho que me ponto de atenção no universo tradicional a gente nunca conseguiu fazer isso e independente de agentes ou não. E ten una percepción que a gente nunca teve um un olhar aqui centralizado de quais são os eventos e todasas

**Aurelio Saraiva:** Ok.

**Thiago Goncalves:** informações relevantes para conseguir montar un contexto relevante proceso de de atendimento. Então quando a gente estava naquela discussão lá naquela trad o ponto mais importante é quais são os eventos, quais são as informaes, o mapeamento dos domínios que comentes domínios, quais são os domínios relevantes para gente conseguir montar esse contexto.

  
  

### **00:05:56**

  

**Thiago Goncalves:** Acho que mesmo na segment cuando a gente tem a gente ainda tem visões fragmentadas entil daquele produto, por exemplo, benefícios, que produto novo, que ali a gente foi un pouco mais chato, falando p a gente tem que mapear todos os eventos relevantes de ser enviados para segment final do do funil. Então falta olhar aquí de quis as informaes relevantes que eu preciso ter eh dentro dessas plataformas aí só

**Ricardo Forcano Garcia:** más

**Thiago Goncalves:** acho que acho que iso para m claro mo claro para mim qu que seria o o diso numa perspectiva de negócio, né? tipo ajudar a direcionar isso e controlar eh essas informações de modo geral, qualidade dessas informações, como a gente faz isso

**Ricardo Forcano Garcia:** más ino primero que precisamos definir una arquitectura completa en en la que cada componente va a ser working progress, ¿no? componentes son working progress porque precisamos nuevos componentes con la bufalow que ainda noemos, ¿no? De interoers, de negocio, etcétera. Eh, ACDP también working progress porque probablemente vamos a querer evoluir en lo futuro en la funcionalidad que que late eh os motores también vamos a querer mudar, ¿no?

  
  

### **00:07:20**

  

**Ricardo Forcano Garcia:** futuro, eh, más o punto e crear esta camada por acima de todo eso que también va a ser working progress porque va a ser una memoria contextual versado 1.0 cero que ainda tal vez no no tenemos visibilidad de todos los dados que queremos consolidar o o cuál es o equilibrio mayor entre memoria contextual mínima pero suficiente más suficiente más precisamos una primera versado deo no deo eh y estado de portfolio no no mundo de Renato vamos a ter adquisisado de nuevos clientes y está dos clientes que ya tenemos as simple as as that no ento que estamos llamando de estado portfólio que

**Thiago Goncalves:** Mm.

**Ricardo Forcano Garcia:** es todo tipo de actividades que facemos con los clientes activos de créditas no que puede ser top crossell cobranza, retomada atendimento de todo eso portfolio. ¿Qué neodono? De facto es Renato porque ese mundo luego tenemos dos personas, Sandona y Camila, ¿no?

**Thiago Goncalves:** Legal. Acho que iso já facilita un pouco. Acho que antes quem estava tentando criar essa visão acaba sendo marketing ali, mas a gente estava com bastante dificuldade de centralizar.

  
  

### **00:08:41**

  

**Ricardo Forcano Garcia:** Marketing marketing es más la parte de adquisis de nuevo podemos en dos adquisis de nuevos clientes,

**Thiago Goncalves:** Uhum.

**Ricardo Forcano Garcia:** gerenciamiento de clientes existentes o que estamos falando aquí y estado de portfolio e gerenciamiento de clientes existentes, no no te marketing desde el punto de vista de que queremos hacer ofertas de crossell de top up y etcétera más no marketing de adquisisado de nuevos clientes, No,

**Thiago Goncalves:** Ahí, só de trazer só mais un ponto.

**Ricardo Forcano Garcia:** para cesar agora eh porque de facto estamos en un comité no en un monográfico más fue bien útil esta conversa a mi sería ser un two pager que que la primera página cómo estamos hoy en las fontes de dados fundacionales, ¿no? Pues habéis avisado dos componentes de plataforma, se habéis dos motores, se avisado dos SDP, que es simplemente para facer un poco state of the art de esas fontes que van a alimentar eh esa memoria contextual o que temos ya o que queda pendiente pela la frente, etcétera. Eh, eso es más estado de situaado, ¿no?

  
  

### **00:09:51**

  

**Ricardo Forcano Garcia:** E luego una segunda página que es más avisado de de esa memoria contextual, ¿no? que lo que estamos falando es que va a ser un subset de esos dados que están las

**Aurelio Saraiva:** Sí.

**Ricardo Forcano Garcia:** fontes, pequeño, más suficiente, tal vez estructurado en una línea de tiempo o no, en una ferramenta que es diferente de segment, ¿no? Eh, y ahí es donde eu trataría de pesquisar un poco no mercado como están facendo otras compañías, ¿no? que de nuevo estamos un poco reinventando algo de aquí, ¿no?

**Thiago Goncalves:** É só peg nesse ponto, a gente já faz isso dentro das factors. Eu ia até trazer isso aqui, tipo,

**Aurelio Saraiva:** He.

**Ricardo Forcano Garcia:** Okay.

**Thiago Goncalves:** é que a gente resolve isso de uma maneira local para o usage específico local. Então hoje num processo de atendimento, cuando iniciar un atendimento con cliente, cada gente monta seu contexto. Então, Đ

**Ricardo Forcano Garcia:** Exacto. Más o punto aquí, ¿eh? Nos componentes plataforma temos un avisado más funcional, ¿no? De tarefas que precisamos facer en torno a os documentos, os activos o clientes, etcétera.

  
  

### **00:11:06**

  

**Ricardo Forcano Garcia:** Eh, nos motores temos un avisado más en torno a procesos de nop en teoría un avisado de cliente más en la práctica vocéfalo que está fragmentada, no no es realmente eso. o que queremos criar aquí en esta memoria contextual deente o tema esencial más que aíña do tempo esa vis única completa do cliente no que una es una visa única do cliente e como de completa depende

**Aurelio Saraiva:** Ok.

**Ricardo Forcano Garcia:** de como de grande o pequena queremos facer no más es un repositorio que eh conectamos todos los dados que consideramos que pueden ser relevantes, que algunos pueden estar llegando a dos componentes otros de SDP, etcétera, eh integrados en un repositorio único, ¿no?

**Thiago Goncalves:** M.

**Ricardo Forcano Garcia:** Eso eso es novo de esta camada. No, en las camadas de Baiso no tenemos una verdadera visa única del cliente, ¿no? Eso principal y tal vez eso podemos estructurar con un alineado tempo do cliente o o no no estoy seguro sobre eso, ¿no? Más vamos a dar una pensada sobre eso, Tiago, de cuál cuál cuál cómo podría paso que tenemos dos preguntas.

  
  

### **00:12:20**

  

**Ricardo Forcano Garcia:** ¿Cómo podemos resolver trade o tradeof entre una memoria contextual suficientemente pequena para que o hay gente pueda acordar rápido ter agilidad en una conversa,

**Thiago Goncalves:** Ev.

**Ricardo Forcano Garcia:** latencia baisa en voz, etcétera, más al mismo tiempo suficientemente grande para dar contexto relevante para que pueda performar bien, ¿no? cómo resolver ese tradeof por un lado y luego qué ferramenta podemos usar para crear esa memoria contextual que tiene que ser única para un mismo cliente, tal vez con una línea de tiempo o no sé si con otras características, ¿no? Digo, se puede traballar un poco en eso. Eh, podemos comentar inclusive de no tanto tiempo, no más 10 minutos no próximo comité, ¿no?

**Thiago Goncalves:** Eu puxo aquí com pessoal tamb paraudar pega o que a gente fazendo factors como

**Ricardo Forcano Garcia:** Perfecto.

**Aurelio Saraiva:** Bon o Mateo Aí só rapidinho, tá? Esse link aí tá é o que start a dúvida no Sérgio, tá?

**Ricardo Forcano Garcia:** Sí, sí.

**Aurelio Saraiva:** projeto. Então assim, vale dar uma lida nesse nesse projeto que saindo aí eh tem uns conceitos bem interessante de usar informação de outra forma, tá?

  
  

### **00:13:33**

  

**Aurelio Saraiva:** Acho que legal a gente dar uma olhada no que que esse projeto estáendo e entender por que iso está chamando atenção às vezes em relación de forma de agente projeto interessante

**Ricardo Forcano Garcia:** Aquí donde se visualizao claro ese conceito de liñado tempo do usuario que crea esa liña tempo de no eso es una referencia e también no tiene que ser exactamente eso más input interesante para pensar no former don bank

**Thiago Goncalves:** No.

**Ricardo Forcano Garcia:** eh eso es una cosa un poco diferente no eh

**Ana Lucia:** Eh,

**Ricardo Forcano Garcia:** bueno te he relasado más eso vería más na base no como un modelo navase que está sendo treinado con todas as transente,

**Ana Lucia:** sí.

**Ricardo Forcano Garcia:** ¿no?

**Thiago Goncalves:** Yo no cono ese no farm. Vámin para ver.

**Ana Lucia:** Tem un podcast que falam No sé.

**Ricardo Forcano Garcia:** Sí, si entendí bien o que eso es que les criaron o seu propio modelo eh fundacional más no de lenguaje, de lenguaje, más de transasoes, ¿no? Es por un lado, elles están faseendo uso, los lls mismooito que hay esta fase uso de opini para todo que tienes que ver conversas con cliente porque aproveitan esas capacidades de lenguaje natural, los YPTs, eh Opus, etcétera, ¿no?

  
  

### **00:15:07**

  

**Ricardo Forcano Garcia:** más luego en paralelo crearon un modelo propio que fue treinado con as transases do cliente que un caso diferente porque el estén moito más histórico transacional que hayente. Haente solote desembolso do préstimo pagamento de boleto e poco máis no más el estacionalidade das contas das taret cartaos de débito de crédito etcétera. uso de todo eso para tener un modelo transacional y y con eso alimentan también as interasoes con clientes dosentes, ¿no? Eh, más no sé todo. Bueno,

**Eduardo Maçan:** Es

**Ricardo Forcano Garcia:** podemos un poco eso también por si te alguna algún input interesante para esta conversa, ¿no?

**Eduardo Maçan:** seguir na mesma linha do e-commerce model deles lá que tamb era acho quees até anunciar primeiro pros do que

**Ricardo Forcano Garcia:** Sí,

**Eduardo Maçan:** bom

**Ricardo Forcano Garcia:** en general los grandes banc bancos están creando ese tipo de modelos, eh, que yo tenía un poco de dúvida hasta que entendí que son de os dados son transasores, no son persas, no son son diferentes, no más nuestro caso, nuestro caso volumen de transaso es es bien pequeño comparado con

  
  

### **00:16:24**

  

**Eduardo Maçan:** Sim,

**Ricardo Forcano Garcia:** o volumen de transasoes dos bancos, ¿no? Eso no no no acredito que eso tenía mucho sentido para ahora mismo.

**Eduardo Maçan:** estavam usando Transformers con dados de transação.

**Ricardo Forcano Garcia:** Exacto,

**Eduardo Maçan:** arquitetura a mesma LMS o parecidas,

**Ricardo Forcano Garcia:** porque el Smillo es de transaso en acumuladas eh de los clientes,

**Eduardo Maçan:** Sí.

**Ricardo Forcano Garcia:** ¿no? Bu continuamos 10 minutos en el próximo comité para ver si eh llegamos a alguna conclusión. Okay.

**Thiago Goncalves:** combinado. Ha.

**Ricardo Forcano Garcia:** E luego otro punto rápido que era ese punto de acompañamiento semanal las arquitecturas de seguros y autis simplemente como mecánica semanal que eh saben que creamos un canal y una mecánica de duas veces por semana ter un update evoluzado no arquitectura de seguros para garantir que no tiñamos más atrasos,

**Eduardo Maçan:** Yeah.

**Ricardo Forcano Garcia:** ¿no? A mi idea era crear tambén para no arquitectura de autoequity porque no sentido tener un seguimento tan de perto do seguro y no tener un seguimiento de autoequity

**Aurelio Saraiva:** Ok.

  
  

### **00:17:31**

  

**Ricardo Forcano Garcia:** más en vez de dos veces por semana, una vez por semana, tanto para seguros como para autoequity, sobre todo para crear esa dinámica con los teams e identificar si tenemos

**Eduardo Maçan:** Mhm.

**Ricardo Forcano Garcia:** atrasos, eh, cuáles son e poder accionar soles rápido, ¿no? se un poco porque en ambos casos tenemos un rockmap ya bastante claro, ¿no? Eh, o que ya falamos, ¿no? Inverso, ¿no?, de que está mucho ligado a funcionalidad de que tenemos que incorporar portal de opera Oes, para esos cases que os consultores ten que ser capaces de resolver bien para poder atingir esa tasa de performance, ¿no? De conversado que oye no temos ainda, ¿no? Que rotma para eso en seguros en auto equity está bastante claro, ¿no? Como siempre pueden acontecer atrasos como como están acontecendo eso que un poco visibilidade de lo que está aconteciendo sobre todo para si hay nos podemos ayudar a en ese tipo de alertas o atrasos quean acontecer cada semana.

**Eduardo Maçan:** Perfeito. Eh, se quiser aproveitar então pra gente ter um uns updates aqui em relação a seguros.

  
  

### **00:18:40**

  

**Eduardo Maçan:** Acho que o ponto mais importante é o acompanhamento da assinatura do contrato lá com a compas. Eh, na sexta-feira a gente mandou as últimas eh considera lá o nosso jurídico pro jurídico da compas. A gente hoje de manhã, Núbia cobrou lá, o pessoal falou: "Olha, a gente está pronto para assinar, só precisa dar o OK do jurídico de vocês, a gente vai para último paso estamos no aguardo foi agora às 8:30 da manhã essa última interação. a pessoa de comercial lá que que acompanhando vai sair da compass, ele também anunciou hoje de manhã, mas isso em princípio deveria atrasar essa porque na mão do jurídico e a gente só perde un pouco caminho ali até uma pessoa indicada pro lugar dele, né,

**Ricardo Forcano Garcia:** Ya.

**Eduardo Maçan:** para para fazer cobranas e o contato que a gente tem dentro que alto. azul que acho que conhece o CEO da Compas. Então a gente também achou que era escalar demais o o assunto naquele momento, mas se de repente isso no andar, é a alternativa que a gente tem no momento para

  
  

### **00:19:48**

  

**Ricardo Forcano Garcia:** No, sobre todo que que no se atrase máis por contado o time jurídico deles, ¿no?

**Eduardo Maçan:** Sim.

**Ricardo Forcano Garcia:** Que fal con Maçan.Vamos a fixar una data de fin de proyecto y si les se tras una semana con jurídico, van a tener una semana menos de traballo para fasero traballo.

**Eduardo Maçan:** Sim. E bom, acho que desse lado é isso. A gente tá com as máquinas prontas pro para enviar pros colaboradores deles. Só est esperando assinatura de de contrato para queimar a largada, como a gente diz por eu.

**Ricardo Forcano Garcia:** Okay. Y luego en autoeguity porque lembro eh Aurelio que se faló que en tres cuatro semanas teníamos todo feito. No sé si continúa pensando mismo.

**Aurelio Saraiva:** Eh, no

**Ricardo Forcano Garcia:** No mismo no que siempre quedan tres o cuatro semanas e que eso como a computasa cuántica que siempre faltan dos años.

**Aurelio Saraiva:** s o problema que demora para iniciar tr cu semanas.

**Eduardo Maçan:** O, pois é, o que dizer, acho que o Aurélio continua confiando nas três, quatro semanas, ele não incluiu ali na as condições para que essas tr qu semanas fossem impossíveis, né?

  
  

### **00:20:55**

  

**Eduardo Maçan:** que eu acho que de realmente de desenvolvimento, eh, é muito claro que a gente precisa fazer até. Deixa eu ver se se eu tô com a apresentação que a gente trabalando aquí um spoiler que foi aquela apresenta que a gente que incluída no no material da da MF de hoje. Só me deixa a pronto dando uma olhada nelas nela. Spoiler, tá? dados ainda sendo sendo consolidados ali, verificados, que a gente estava eh buscando uma visão parecida com aquela que a gente teve de seguros, né? Eh, uma coisa que para mim me me d um certo, digo conforto, mas que a gente está hoje em 45% de 6,9%. Então assim, existe un gap, mas ele não é gigantesco, né? E aí as a gente vendo o que a gente esta tentando refinar desses números e sonas eh funcionalidades aquí. Pera aí. Ah, que modo de apresenta que fala skip instant

**Ricardo Forcano Garcia:** Sí, más que que que esa tasa de conversar eso, difícil de de mover, eh, lo negocio que cada cada 10 puntos básicos son importantes la

  
  

### **00:22:40**

  

**Eduardo Maçan:** a que aí o nosso problema acabar. acendo. Pronto, aquí que esse slide estava escondido e porque a gente tá trabalhando nele, né? Eh, essas apostas aqui de outubro são as características que a gente tem mapeadas para fechar o gap. A questão é que essas funcionalidades, duas coisas, uma que essas funcionalidades, esses corner case, eles estão bem distribuídos entre todas as funcionalidades aquí. Era coisa que a gente comeou a mergulhar agora é que muitas delas est disponíveis pro consultor humano atuar e fazer coisas pelo cliente. Ele não consegue fazer edi complexas, etc. Mas coisas que o cliente poderia fazer, ya tem ferramentas para conversando com o cliente fazer por ele. Uma questão que a gente come identificar o pessoal tava comeando a investigar, será que falta algum incentivo? Será que existe alguma coisa que dentro dessa nova arquitetura as poas que acesso no tenmo eh bom incentivo para para poder resolver a questão do cliente? Porque na arquitetura antiga eles t lá eh comissões etc, novas a gente ainda tem. Isso é uma otra coisa que come a surgir de questionamento, uma vez que existe funcionalidade.

  
  

### **00:24:02**

  

**Ricardo Forcano Garcia:** No paso que eso es bien importante. A miña hipótese sería que no es un tema de incentivo, un tema de coñecimiento.

**Eduardo Maçan:** Bem, bem.

**Ricardo Forcano Garcia:** Es simplemente que o consultor estive durante años anos facendo cosas de unito y agora temos una nueva forma de facer. o primer día consultor inclusive no sabe cómo ser en una nova ferramenta no importante que fale Maçancon

**Eduardo Maçan:** Sí,

**Ricardo Forcano Garcia:** Renato para transmitir esa preocupa que funcionalidades que hay gente ya

**Eduardo Maçan:** perfecto.

**Ricardo Forcano Garcia:** desenvolvió que ya están disponibles asamos que no están siendo ainda utilizadas o bien utilizadas los consultores. Eso puede requerir un traballo de dar mejor conocimiento formasado a los treinamentos, a los consultores para entender o que les pueden facer, M.

**Eduardo Maçan:** Perfeito. Inclusive na nossa reunião mais cedo de de C sobre esse material que esta sendo produzido, a gente estava elencando possíveis eh riscos e situaes que poderi fazer com quea curva de ado fosse menor do que esperes que a gente levant justamente essa questão do concimento e ser uma ferramenta nova em alguns pontos simples do que anterior, né?

  
  

### **00:25:24**

  

**Ricardo Forcano Garcia:** Eso seguro,

**Eduardo Maçan:** que precisar exato.

**Ricardo Forcano Garcia:** inclusive siendo más simple diferente eso siempre para operas siempre

**Eduardo Maçan:** É diferente.

**Ricardo Forcano Garcia:** una queda, no precisa aprender una nueva forma de facer Inclusive es sigue siendo

**Eduardo Maçan:** E aí, né,

**Ricardo Forcano Garcia:** mayor que antiga, ¿no?

**Eduardo Maçan:** y um ponto de discussão sempre é que a gente acabar caindo nessa discussando a gente se considera apto suficiente dentro do que a gente entreg para subir un pouquinho aqui o volume da e eu trouxe isso.

**Ricardo Forcano Garcia:** Volumen es totalmente secundario,

**Eduardo Maçan:** Perfecto.

**Ricardo Forcano Garcia:** ¿no? sobre o volumen. O volumen podemos facer en descembro, no preocupas cero con volumen porque porque una vez que ya tasa de conversado

**Eduardo Maçan:** Perfecto.

**Ricardo Forcano Garcia:** podemos pasar así o volumen en un día no

**Eduardo Maçan:** Cinco.

**Ricardo Forcano Garcia:** no que una preocupa volumen. La única preocupa hoy es atinguir a casa al algo de conversado una

**Eduardo Maçan:** Ok.

**Ricardo Forcano Garcia:** vez que eso aconte semanas cu semanas un mes o que sea o problema de resumen de volumen está resolvido soño.

  
  

### **00:26:36**

  

**Ricardo Forcano Garcia:** Ok.

**Eduardo Maçan:** Sim. Eh, tem a questão do do do dos números, né? Que cadê aquí? Esse esse 6.9, por exemplo, um alvo móvel, foi seis no passado, então ele tamb varia quando a gente olha para ele de novo. E assim, esses números intermediários aqui, como a gente tá lidando con eh tantos

**Aurelio Saraiva:** Yeah.

**Eduardo Maçan:** leads, tamb tem una variación grande, un lead representa bastante nesse nesses números, né? Então por isso que o pessoal fica caindo nessa do eventualmente a gente precisaria de uma maior.

**Ricardo Forcano Garcia:** Por eso esto precisamos tener esto porque precisamos tener un camino para atingir objetivo más sabendo que esto es una hipótese tenemos muitas hipótesis en esa slide, ¿no? Ahora tenemos que facer traballo, desenvolver esa funcionalidad de entregar, garantir que os consultores coñesen, están usando, etcétera, etcétera. Las próximas semanas, en las próximas semanas iremos viendo cómo va aumentando a tasa de conversado. Iremos decidiendo, ¿no?

**Eduardo Maçan:** Y aí una cosa que esta combinando con eles também que a gente tá fazendo esse trabalho agora.

  
  

### **00:27:44**

  

**Eduardo Maçan:** Isso, óbvio, tá consumindo bastante do até uma preocupação que Aurélio trouxe para mim no nosso ano ano mais cedo, né? Está consumindo bastante de produto e aí o gargalo que a gente tendo nem é tanto na implementa é nas definições, nos alinhamentos, né? E aí até a minha proposta seria, beleza? A gente tá trabalhando nesse material, a gente refinando esses números, mas vamos tentar usar a maior parte desse material, desses números atualizados para MF do final do mês, pra gente ter que trabalhar em dois materiais também e a gente tentar preservar o tempo de produto ali pra gente covers.

**Ricardo Forcano Garcia:** No entendido. Que precisamos ter estos números para garantir que estamos no camiño certo, ¿no? Eh, ya tendo, vamos a tratar de evitar eh distraer o time de producto con este tipo de análisises,

**Aurelio Saraiva:** Eu

**Ricardo Forcano Garcia:** ¿no? Las próximas semanas.

**Eduardo Maçan:** Sim, mas a gente tá fechar

**Ricardo Forcano Garcia:** Foco total foco total. las próximas semanas desenvolver, impactar, medorar la tasa de conversado y ya vemos cómo vamos avanzando ahí, ¿no?

**Eduardo Maçan:** perfeito. Aurelio prometió que una semana más resof.

**Aurelio Saraiva:** não prometi nada disso aí. Eu prometi lá atrás lá, mas

**Ricardo Forcano Garcia:** Bu, vamos a ir viendo. Okay, cesamos aquí, ¿no? Obrigado. Ciao. Chao.

**Eduardo Maçan:** Valeć.

**Aurelio Saraiva:** que Yeah.

**Eduardo Maçan:** Yeah.

**Renato Zannon:** Alo.

  
  

### **La transcripción finalizó después de 00:29:20**

  

*Esta transcripción editable se generó por computadora y puede contener errores. Los usuarios también pueden cambiar el texto después de que se 
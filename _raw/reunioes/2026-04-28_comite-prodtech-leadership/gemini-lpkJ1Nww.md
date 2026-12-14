# ð Las notas  

 abr 28, 2026

## Comitê ProdTech Leadership

Invitado [Gabriela Marques](mailto:gabriela.marques1@creditas.com) [Aurelio Saraiva](mailto:aurelio.saraiva@creditas.com.br) [Ann Williams](mailto:ann.williams@creditas.com.br) [Thiago Goncalves](mailto:thiago.goncalves@creditas.com) [Renato Zannon](mailto:renato.zannon@creditas.com.br) [Ricardo Forcano Garcia](mailto:ricardo.forcano@creditas.com) [Ana Lucia](mailto:ana.lucia@creditas.com) [Marcos Masuchi](mailto:marcos.masuchi@creditas.com) [Igor Oliveira](mailto:igor.oliveira@creditas.com) [Fabricia Doria](mailto:fabricia.doria@creditas.com) [Eduardo Maçan](mailto:eduardo.macan@creditas.com) <carlos.shintani@creditas.com> <pedro.freitas@creditas.com.br> [Carolina Gancev](mailto:carolina.gancev@creditas.com) [Augusto Ikuta](mailto:augusto.ikuta@creditas.com.br) [~~Fabio Margulies~~](mailto:fabio.margulies@creditas.com.br)

Archivos adjuntos [Comitê ProdTech Leadership](https://calendar.google.com/calendar/event?eid=b3Nic2hxZGVoZjhvMGViZTRxbW9pcjVxdWlfMjAyNjA0MjhUMTcwMDAwWiByaWNhcmRvLmZvcmNhbm9AY3JlZGl0YXMuY29t)

Registros de la reunión [Transcripción](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?usp=drive_web&tab=t.cesufkjsrahe) [Grabación](https://drive.google.com/file/d/1KdgN6yxmShV34fI8MICOflm2-qohvoS9/view?usp=drive_web) 

  
  

### Resumen

La reunión se centró en la nueva arquitectura de agentes conversacionales para manejar conversaciones desordenadas de largo plazo y se abordaron los desafíos en la orquestación multicanal.  
  
**Arquitectura y Conversaciones Largas**  
La nueva arquitectura prioriza la separación entre políticas y experiencia para construir memoria y manejar la recolección caótica de información. Se decidió que el concepto de conversación desordenada debe ampliarse temporalmente para durar semanas en procesos largos, como la autoevaluación.  
  
**Orquestación Multicanal y Agentes**  
El principal desafío es construir un agente que orqueste y controle las jornadas multicanal con flujos no lineales. Se identificó la capa intermedia como el punto crítico para gestionar la orquestación, la toma de decisiones y la persistencia de datos.  
  
**Automatización y Design System**  
La estrategia de desarrollo de producto contempla la automatización de tareas y la integración del Design System con el modelo de handoff a través de código. El equipo trabaja en transformar el Design System existente para que sea legible por IA y están discutiendo la unificación de los 3 Design Systems actuales.

  
  

### Próximos pasos

  - \[Marcos Masuchi\] Compartir Rediseño Producto: Compartir con el equipo el progreso del rediseño de la forma de trabajar de los equipos de diseño y producto.
  - \[El grupo\] Ejecutar Experimentos Figma: Realizar experimentos con agentes dentro de Figma utilizando el ambiente del Design System.
  - \[Eduardo Maçan\] Coordinar Experimento Figma: Hablar con el equipo para identificar la primera oportunidad de implementar la prueba del experimento en Figma.
  - \[Carolina Gancev\] Incluir Aurelio Discusión: Incluir a Aurelio Saraiva en la discusión y monitoreo sobre el punto de unificación del Design System.
  - \[Thiago Goncalves\] Coordinar Jueces Hackathon: Comunicar a los interesados en ser jurados para el hackathon de datos que se realizará en la próxima imperson.
  - \[Thiago Goncalves, Aurelio Saraiva, Mar\] Crear Componentes MCP: Trabajar en la creación de componentes que faciliten la construcción de MCPs para las aplicaciones.
  - \[Eduardo Maçan\] Dejar Lista Contactos: Dejar una lista de contactos (Ronaldo y Jonatas) para atender asuntos durante su ausencia por vacaciones.

  
  

### Detalles

  - **Discusión sobre la Nueva Arquitectura de Agentes Conversacionales**: La conversación se centró en la nueva arquitectura propuesta, que enfatiza la separación entre políticas y experiencia, lo cual facilita la construcción de memoria a lo largo de la conversación. Este modelo permite la recolección caótica de un gran lote de información, validando políticas solo cuando la información requerida está completa ([00:00:00](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.1xvir7o10g08)).
  - **Conversaciones de Larga Duración y Precios Dinámicos**: Ricardo Forcano Garcia sugirió que el concepto de "conversación desordenada" debería ampliarse temporalmente para durar días o semanas, como en procesos largos como el de la autoevaluación (autoequity). También se destacó la idea de la fijación dinámica de precios (pricing) a lo largo de la conversación, donde el rango de precios se estrecha a medida que se recopilan más datos del cliente ([00:01:28](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.45cqupcneta8)).
  - **Inteligencia en la Recolección de Datos**: Se propuso que el modelo no solo debería tener una fijación de precios dinámica, sino también inteligencia para determinar cuál es el siguiente dato necesario para maximizar la propensión del cliente a continuar la conversación ([00:02:56](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.o7khiaipbxho)). Marcos Masuchi señaló que la conversación actual simula demasiado un formulario de contacto (lead form), y la práctica requerirá una gestión diferente de las interacciones caóticas del cliente ([00:04:29](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.yivsbn8d22ic)).
  - **Experiencia del Cliente y Tasa de Interés**: Ana Lucia expresó su preocupación por la experiencia pasada donde los clientes no continuaban el proceso si la tasa de interés inicial no era atractiva, a pesar de que se refinaba después ([00:05:39](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.g3xtn69wte8y)). Se discutió si se debería calcular una tasa estimada inicial o invertir en motores de inteligencia para ofrecer una tasa más precisa con menos datos ([00:07:12](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.useu7mmhj9jh)).
  - **Integración de Venta y Recolección de Información**: Marcos Masuchi mencionó que el modelo propuesto colapsa la captación de clientes (lead) y la venta en el mismo momento, por lo que la arquitectura no solo debe capturar y almacenar información, sino también integrar un agente de ventas para cerrar la transacción. Ricardo Forcano Garcia coincidió en que el agente debería ser único para manejar todo el proceso ([00:08:38](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.a187ot264zxb)).
  - **Enfoque en la Orquestación Multicanal del Agente**: Thiago Goncalves enfatizó que el objetivo es una jornada multicanal con flujos no lineales, por lo que el principal desafío es construir un agente que orqueste y controle bien estas jornadas. Aurelio Saraiva comentó que la arquitectura permite ambos caminos (lineal y no lineal), pero el punto clave es la orquestación en la interfaz con el cliente ([00:09:46](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.a6yo4bxy2fd7)).
  - **Persistencia de Datos y Contexto de Conversación**: Igor Oliveira destacó la importancia de la persistencia de la propuesta y el contexto de la conversación, para que si un cliente regresa, el sistema retome el estado de la propuesta sin tener que rehacer el proceso ([00:13:25](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.lbrp7su1823k)). Aurelio Saraiva confirmó que la plataforma de propuesta actual ya persiste la información a lo largo del tiempo, y es posible continuar la jornada en diferentes canales ([00:14:52](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.8kdblz8z2nam)).
  - **El Desafío de la Capa Intermedia de Arquitectura**: Ricardo Forcano Garcia identificó que el principal desafío de diseño no está en el front-end ni en el back-end (agentes), sino en la capa intermedia para orquestar la multicanalidad, la toma de decisiones y la persistencia de datos ([00:16:13](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.8goo92kxdmi2)). La orquestación debe incluir la interacción entre el agente del cliente y el agente interno ([00:17:24](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.ekzmgv9lbm6t)).
  - **Ampliación del Valor Más Allá de la Tasa**: Gabriela Marques sugirió que la estrategia de ventas y los agentes deben ayudar a los clientes a enfocarse no solo en la mejor tasa, sino también en la mejor solución de valor que Creditas ofrece ([00:17:24](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.ekzmgv9lbm6t)). El objetivo es que el cliente priorice la propuesta de valor y los diferenciales de la empresa, incluso si el costo es ligeramente superior ([00:18:48](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.hvxvo786tzq8)).
  - **Automatización del Proceso de Desarrollo de Producto y Diseño**: Marcos Masuchi presentó la estrategia para rediseñar el trabajo de los equipos de diseño y producto, enfocándose en tres etapas: automatización de tareas con herramientas existentes, colapso de etapas de trabajo (como prototipado conjunto), y la visión futura de un ciclo de desarrollo 100% impulsado por agentes autónomos ([00:26:35](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.1niiv22ovy6u)). Se está automatizando la escucha activa de señales, el análisis de mercado, la generación de hipótesis y la documentación ([00:27:53](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.olbjxe6fenkv)).
  - **Creación de 'Skills' Transversales y Prototipado**: Un punto transversal en la automatización es la creación de 'skills' específicas que no solo aplican a producto y diseño ([00:27:53](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.olbjxe6fenkv)). Ricardo Forcano Garcia reforzó la práctica de trabajar con prototipos como método habitual para las conversaciones de diseño y producto ([00:32:26](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.6zlt6lv4392i)).
  - **Integración de Design System y Handoff con Código**: Carolina Gancev destacó que el cambio principal en diseño es la integración del Design System con el modelo de handoff a través de código, donde los componentes se construyen en el código y en Figma simultáneamente ([00:36:49](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.ciotl4llo1iv)). Este proceso implica la creación de componentes a nivel atómico y molecular (templates) que se retroalimentan entre el código y Figma ([00:37:54](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.how4i0fpwsvn)) ([00:40:38](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.khtxss5i9o6y)).
  - **Desafíos en la Arquitectura de Componentes Compuestos**: Aurelio Saraiva señaló que es necesario entender cómo interpretar componentes compuestos en Figma para que el código pueda reutilizar componentes preexistentes en la estructura, evitando la replicación de código innecesaria en el front-end ([00:39:13](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.4tor8goua5vs)). Carolina Gancev mencionó que el equipo está trabajando en un modelo de diseño atómico que incluye tanto átomos (botones) como grandes moléculas (templates) para abordar esto ([00:40:38](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.khtxss5i9o6y)).
  - **Unificación de Múltiples Design Systems**: Carolina Gancev informó que están en el proceso de transformar el Design System existente para que sea legible por IA (AI readable) y existe una discusión en curso sobre la unificación de los tres Design Systems actuales, ya que las nuevas herramientas de IA pueden traducir lenguajes de código ([00:43:09](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.kxsrx1nmp2dp)) ([00:45:37](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.cxz08nh90i8s)). Marcos Masuchi solicitó la realización de pruebas en el ambiente del Design System de Figma con los agentes ([00:44:20](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.3u3e2qnilpmi)).
  - **Anuncio de Evento y Discusión de Componentes MPC**: Eduardo Maçan comunicó su salida de vacaciones por dos semanas ([00:47:20](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.uxzfpsp1fi4w)). Thiago Goncalves anunció un "hackathon de datos" en el próximo Imperson centrado en la construcción de agentes de análisis y mencionó que ellos y Aurelio Saraiva están trabajando en la creación de componentes para facilitar la construcción de MPCs (Componentes Principales) de las aplicaciones ([00:45:37](https://docs.google.com/document/d/1EijKzDK3IifShzzD8rhFYZiXKSar13sUAiglpkJ1Nww/edit?ouid=108913238464406425154#heading=h.cxz08nh90i8s)).

  
  

*Revisa las notas de Gemini para asegurarte de que sean precisas.* [*Obtén sugerencias y descubre cómo Gemini toma notas*](https://support.google.com/meet/answer/14754931)

*Cómo es la calidad de* ***estas notas específicas?*** [*Responde una breve encuesta*](https://google.qualtrics.com/jfe/form/SV_9vK3UZEaIQKKE7A?confid=oos74nYvLbaD_i9p438kDxIVOAIIigIgABgFCA&detailid=standard&screenshot=false) *para darnos tu opinión; por ejemplo, cuán útiles te resultaron las notas.**  
*

# ð Transcripción*  
*

 28 abr 2026

## Comitê ProdTech Leadership - Transcripción

### 00:00:00

   
**Aurelio Saraiva:** Ago.  
**Eduardo Maçan:** Bentar  
**Marcos Masuchi:** fue  
**Ricardo Forcano Garcia:** M.  
**Eduardo Maçan:** eh muito legal acho que fala muito com o design da nova arquitetura que a gente tem discutido, né, Aurélio por conta da da separação entre políticas e experiência porque aquí a gente falando de uma memória que vai se construindo ao longo da conversa, né? um padrão até bem estabelecido ali em agentes conversacionis e eh a diferencia dos dos fluxos que a gente tem hoje em que cada etapa ou entre etapas a gente coleta informação e invalida uma política. Aqui nesse exemplo a gente coletando um grande lote de informaes e eventualmente a gente só tá validando quando um desses blocos fica verde, né? Então assim, eh, é quase que um pré-requisito para gente ter essa essa esse fluxo mais, entre aspas caótico assim de coleta. a gente ter essa separação de políticas e uma revisão bem feita dessas políticas para apoiar esse tipo de de iniciativa. Mas muito legal. Aliás, parabéns pelo pela versão vibe codada do do WhatsApp aqui no exemplo.  
**Aurelio Saraiva:** Nie.  
**Ricardo Forcano Garcia:** Sí, no ben legal para pensar sobre que un bon exemplo que deberíamos en general que es las conversas sobre mo como este, ¿no?  
   
 

### 00:01:28

   
**Ricardo Forcano Garcia:** Para conversar sobre cosas concretas, ¿no? Conitos, etcétera, ¿no? Eh, varios comentarios rápidos. Uno eh o exemplo cobre Ben esa idea de desordenada no eh o conceito de abertérate también un concepto temporal no que ahora entendo que estamos abriendo y cesando as conversas eh en un prazo que no sé exactamente cuál es. No sé cuál es o detonante de fesar eh una conversa. Eh más a idea aquí sería ter a conversar a luo dos días, semanas. Por ejemplo, el autoe equity, que puede ser un proceso longo, tomar, ¿no? Un sistema que está continuamente aberto y cuando hay gente consigue retomar eh por actividades do cliente continúa o sistema sobre o estado eh de último punto da conversa, ¿no? Es un punto tal vez adicional. Y luego otro punto, ese conceito que Sergio faló en varias ocasiones, que es bien interesante, importante para para futuro, que esa idea de precifica o dinámica a longo da conversa conforme hay entt más dados do cliente, ¿no? Ahora mismo tenemos un modelo que para poder entiendo eh, que para poder coger los engines de pricing, precisamos tener toda una serie de dados y luego ya corremos y tenemos un preso, ¿no?  
   
 

### 00:02:56

   
**Ricardo Forcano Garcia:** La idea sería que de la misma manera que vamos colectando dados y tenemos más caisiñas en color verde, ¿no? Podemos ter como un preo dinámico que el primero punto conos pocos dados puede ser un una banda, un rango grande, ¿no? De dosuros más conforme vamos colectando más dados vamos estreito, ¿no? Vamos un poco afinando y puede ser un elemento que puede formar parte de conversa do consultor o doyente con cliente, ¿no? la primera estima de cuál puede ser a banda de Juros, etcétera, ¿no? Eh, e inclusive pensando sobre eso, eh, podríamos también pensar eh cuál es o no sé si en en el modelo actual tenemos un modelo lineal eh en el sentido de que trata de pesquisar o hay de eh también de forma lineal o no tanto. más si fuera así podríamos tener también un modelo no solo de precificación dinámica, sino también de cuál es o siguiente dado que preciso colectar para maximizar a propens a continuar a conversar con cliente. No sé si me expliqué bien, ¿no? un poco dar ese dinamismo no solo en mayor flexibilidad de colectar dados, sino también en mayor inteligencia de cómo hay gente va progresando una conversa en  
**Aurelio Saraiva:** Mhm.  
   
 

### 00:04:29

   
**Ricardo Forcano Garcia:** términos de pricing, en términos de propensa o inclusive en otras dinámicas, No.  
**Marcos Masuchi:** Boa. Vou v ser breve aquí até para para dar tempo de todo todo mundo falar. O primeiro bem legal mesmo. Ai, ai, bacana. Eh, esse é um tema que a gente a gente tratando disso dentro de uma conversa que sobre qual seria o nosso nosa v chamar de aquisição, mas no fundo a nossa distribuição de produto no modelo de agentes. E aí, Aurel, cara, eu só fiquei, eu só senti uma uma coisa aqui, um feedback para para melhoria, acho que dois pontos principais, um deles, eu acho que aquí a forma como a gente colocou a conversa muito ainda um cliente descrevendo nosso lead form. É como se cliente tivesse olhando pro Lead Form e falando assim, ah, a primeira informação é tal, a segunda informação é tal, a terceira é tal, o que obviamente para primeira versão tá ótimo, mas na prática vai acredito que será assim. Acredito que será uma coisa como como a gente usando termo aqui caótico, que o cliente vai e volta e some bloqueia, não desbloqueia. A gente tem que, no caso do WhatsApp, gerenciar a meta, ver se o número caiu. Então acho que é mais isso é uma cabeça diferente da de hoje.  
   
 

### 00:05:39

   
**Marcos Masuchi:** O outro tema, a gente está estudando muito a muito, né, mais ou menos últimas duas semanas, os a forma como alguns marketplaces ou players est usando a gente para aquisição de clientes. E aí existem vários modelos. Existe modeloonde você tem um agente dentro de marketplace que capturando informação e que pega aquilo e vai atrás de um broker. Existe um agente que acreditas lanç agente que vai capturar cliente e ao que iso muda a a muda o teor da conversa e muda a dinâmica da conversa também. Então só queria destacar essas nuances que a gente vai aprendendo no tempo que son diferentes do que a gente conhece hoje, que é um cliente descreveu o LF.  
**Ana Lucia:** Boa. Eh, o meu ponto conecta un pouco com que trouxe, Ricardo do da oferta dele ter que preencher muitas coisas, mas conectando com experiado. A gente no pasado gera proposta pro cliente com pouquíssimas coisas e aí a gente refinava taxa depois, principalmente para B2C, né, parceiros, etc. O efeito que a gente percebeu que os clientes eles não continuavam na jornada com a gente eh para gente refinar essa taxa. Então acho que nesse momento da gente pensar aí, né, nessa nova estrutura, a gente tem que pensar un pouco nessa experiência que a gente teve com os clientes, embora que o formato seja diferente, que as pessoas quando v taas normalmente elas desengajam se a taa no atrativa.  
   
 

### 00:07:12

   
**Ana Lucia:** E aí eu não sei se aqui é a gente talvez calcular uma taxa mais chutada que nem a gente fazia ou se a gente deveria se provocar em investir mais em inteligência dos nossos motores para com menos dados conseguir dar uma taxa mais assertiva sabe porque no passado acho que o ponto foi que a gente dava uma taxa muito chutada aqui.  
**Aurelio Saraiva:** He.  
**Ana Lucia:** M.  
**Ricardo Forcano Garcia:** No,  
**Aurelio Saraiva:** M.  
**Ricardo Forcano Garcia:** que dos cosas no o segundo, por supuesto, deberíamos mellorar inizo, más o primero también es más ter esa inteligen inteligencia internamente y luego tenemos que tener un modelo para pensar en cuándo poder facer el uso de más va entiendo que como José Faló en algunos casos puede ser contraproductivo más en otros casos puede ser como las resort antes de perder o cliente no si o cliente está buscando explícitamente querer una tasa porque está comparando varias ofertas en ese mismo momento para tomar una ehente no te todos os dados para tener una tasa, podemos directamente perder o cliente o podemos tratar de competir con una tasa que mayor posible e de en ese momento, ¿no? un tema que tiene bastantes nuances para traballar más conceptualmente o hecho que tenemos que mover movimentar en esa No.  
**Marcos Masuchi:** Ô pessoal, desculpa de sóar rapidinho, é um pontinho só que que é bem relevante.  
   
 

### 00:08:38

   
**Marcos Masuchi:** Uma coisa que a gente tem discutido também com o time de marketing, esqueci de falar é que é que essa essa conversa ela colapsa agora que ponto que o Sérgio colocou o lead com a venda. Então no fundo na nossa cabeça hoje é lead, oferta, jornada e venda, né? o consultor de vendas. Aqui a venda ela acontece no mesmo momento. Então não é só uma arquitetura que vai capturar informação e vai armazenar. É uma arquitetura também que de alguma forma tem que ter um agente, sei lá, um agente de vendas aqui, aquele do Decker plugado para poder vender também, convencer. É que eu lembrei disso agora quando a Lu falou do preo, tá? Então esse é ponto relevante também.  
**Aurelio Saraiva:** Hm.  
**Ricardo Forcano Garcia:** No, exacto.  
**Marcos Masuchi:** Oi. Yeah.  
**Ricardo Forcano Garcia:** Por eso yo pregunté que no sé si o hay gente de como de lineal es porque para mí es todo o mismo hay gente, No.  
**Thiago Goncalves:** Eh, eu tô até tentando confirmar aquí con Decker se, mas eu ten certeza que é linear. Ele segue algumas etapas ali, mas ele vai pulando de etapas e afins, vai dependendo un pouco. Não necessariamente ele é linear, mas eu confesso que ainda talvez est un pouco confuso aqui.  
   
 

### 00:09:46

   
**Thiago Goncalves:** Ah, acho que o exemplo foi ótimo, mas o o que que a gente querendo? a gente tá querendo uma jornada multicanais, que uma das coisas que a gente falou até ontem lá na das MR de e que o fluxo no seja necessariamente fluxo linear, pode ser un fluxo paralelizável em cima das regras específicas, né, do que regras de precedas ali que vá no no orquestrador. Então no final, se isso que a gente quer, ah, eu entendo que o grande a grande mudança de chave aquí seria a gente conseguir construir um agente que contrass jornadas, que para mim seria o agente talvez que o Becker ehendo fluxo un pouco mais completo, porque eh para mim a a A, o principal ponto é conseguir orquestrar isso bem e controlar esse fluxo bem. Então, acho que a grande dificuldade mora ali. Então, eu acho que onde a gente deveria focar, porque pela pa discuss que a gente indo para caminho que ser possível. Agora construir esse agente que vai ser a grande dificuldade.  
**Aurelio Saraiva:** Eh Ismael do ponto de vista de arquitetura,  
**Igor Oliveira:** ha  
**Aurelio Saraiva:** a gente consegue seguir por por ambos os caminhos aqui, tá? E aonde não tem essa essa limita o ponto na camada da frente ali que essa interface com cliente que a gente precisa orquestrar, né?  
   
 

### 00:11:24

   
**Aurelio Saraiva:** Tipo, a plataforma di o que que disponível pro cliente, sabe? Eh, e o agente ter que tem um pré-requisito aí o agente decidir a ordem que vai coletandoas informa medida que quiser, né? Só que aí, só que aquí ten dois modelos diferentes, Thaago? Aqui eu ten um processo onde eu t informando várias coisas acontecendo en várias etapas diferentes, né? Não é un fluxo tão linear, né? Quando por exemplo para un fluxo má linear, tipo aquí avan documentoscopia, biometria, né? Ou seja, ten etapas muito claras, né? Claro, esas etapas aquías estrquestradas talvez por agente también para dizer qualor ordem, né? Dark disponível,  
**Thiago Goncalves:** Ok.  
**Aurelio Saraiva:** mas eh ten etapas claras, né? Eu também posso levar mesmo fluxo aquí, né, para modelo de eh cadê aquí que eu posso levar tamb para modelo simplesmente coloco todas etapas vez aquí biometria, documentoscopia aquí apresento todas etapas mesmo tempo sa opo fronte pensar como interagir con cliente por baixo da plataforma recebe es dados y depende camada de agente para orquestrar.  
**Igor Oliveira:** que bem na linha do que vocês estão falando acho que a bem legal discuss cono claro a a questão que troue aquí a Carol dea necessidade da linear da capta a da informa que acho que que acho que vai de encontro trou que são os próximos passos disso é trazer asras dimensões paraa discussão, né?  
   
 

### 00:13:25

   
**Igor Oliveira:** Que una delas é essa que acho que a gente pode chamar de orquestra mas cabeça tava assim aquí captura de dados tem uma coisa que o que entrego pro cliente e aí cada coisa que eu entrego ou posso entregar pro cliente necessidade da captação de um pacote de dados. Confronto que o Ricardo trouxe, por exemplo, se eu quisesse para perfil X trabalhar um pré-aprovado ou uma aprovação simples ou uma simula precisaria provavelmente moito menos dados do que aprova final ou uma proposta final. Então poderia ter essa outra camada que poder ser orquestra tamb conseguiria eh trabalhar cones dados de forma livre para entregar alguma coisa pro cliente ou ele só consegue essa camada se fizer um OTP, enfim, nis coloca por cima disso. E o outro ponto que a passou desapercebido aqui, mas é muito importante e talvez a arquitetura esteja resolvendo, que mais longe é o que o Ricardo trouxe como janela de conversa li Ricardo, sei se li errado, é mais no estado da proposta de ser fechar e depois que ser refeito numa volta de cliente como a gente sabe que hoje acontece alguns clubes. Então porque a conversa pelo pela meta se for no WhatsApp vai fechar anyway, mas a proposta estando aberta e estando gravado todos esses dados é como sea tivesse viva ali sei todo o contexto do cliente posso ter um arquivinho de memória, sei lá, a gente pode pensar n coisas para ajudar o agente a a se relacionar.  
   
 

### 00:14:52

   
**Igor Oliveira:** Então, resumindo, acho que todo gira em torno desse mesmo conceito. conceito de captação de informação não linear abre espao para construção de n outras dimensões em cima disso pra gente poder aí reconstruir a jornada como mostrou nos exemplos aí né n coisas que talvez alguns que a gente nem consegue vislumbrar ainda possam surgir quando for quando a gente for trabalhar lá no mundo agêntico do GPT ou do Gemini ou do COD que que acontecer com os marketpla da vida, né? Mas era comentário que vai de conta que estavando.  
**Aurelio Saraiva:** Eh, eh, já falei um pouco, mas só o último que eu falei sobre quest de persistência, né? Eh, prop persistir ao longo do tempo e dentro da da do que a gente tem hoje, Ricardoa persiste, então se a pessoa voltar daqui a dois dias, daqui a tr dias, daqui a qu dias, daqui a do anos, a gente tem essas informações, tá? Em termos de em termos de plataforma da proposta eh bruta, agora contexto da da conversa, né? Isso não tá englobado aqui dentro da como a gente falando de arquitetura. Isso muito talvez na camada dos agentes ou na camada de comunicação de como é que eles abrem nessa strad de comunicación com cliente WhatsApp aí depois mudou para un canal diferente né?  
   
 

### 00:16:13

   
**Aurelio Saraiva:** Mas hoje se a pessoa começa no canal de WhatsApp do dias depois volta cair na web tranquilamente da onde ela parou. dentro do modelo hoje posible iso tranquilamente  
**Ricardo Forcano Garcia:** Sí, no son un segundo.  
**Aurelio Saraiva:** Tak.  
**Ricardo Forcano Garcia:** Gabi San no está claro, no que o desafío aquí entendo, eh, sabrán no está en la parte deent porque estamos creando con componentes, con esa modularidad, etcétera.  
**Aurelio Saraiva:** Mhm.  
**Ricardo Forcano Garcia:** E tampoco va a estar en la parte de frontend porque vamos a poder telas canales que hay gente que ter eh desenvolverl va a ser cada vez más fácil, ¿no? está en la en la camada intermedia, ¿no? Eh, pasemos a orquestas multicanal,  
**Aurelio Saraiva:** Hm.  
**Ricardo Forcano Garcia:** verdaderamente multicanal desde el punto de vista de a toma de decisores a persistencia dos dados, eh a mudanza de un canal a otro, etcétera, ¿no? Ese ese un poco lo que entiendo que tenemos que diseñar, bien e traballar en las próximas semanas, meses, como crear esa arquitectura multicanal, ¿no? incluindo, por cierto, eh as conversas toyente, ¿no? Porque eso acontecer,  
**Aurelio Saraiva:** Mhm.  
   
 

### 00:17:24

   
**Ricardo Forcano Garcia:** ¿no? Que no vamos a ter telas como esta, sino vamos a ter unente do cliente conectando, entiendo que vía protocolo tu ayente, ¿no? A tuúa con unente interno también. Eso es parte de esa multicanalidad de que tenemos que orquestar de una arquitectura única,  
**Gabriela Marques:** ponto que trouer sobre sobre que que penso, né?  
**Marcos Masuchi:** Ru som só para mim ou para todo mundo?  
**Gabriela Marques:** Sí.  
**Aurelio Saraiva:** No, por aquí está  
**Ricardo Forcano Garcia:** te M.  
**Fabricia Doria:** Precam.  
**Marcos Masuchi:** A robótica  
**Presentación de Aurelio Saraiva:** M.  
**Aurelio Saraiva:** Sí.  
**Ana Lucia:** O fone vai acabando bateria.  
**Renato Zannon:** Aha.  
**Ana Lucia:** Y ahí  
**Gabriela Marques:** Melhor do  
**Marcos Masuchi:** melhorou. Voltou a velocidade 1x. M. Yeah.  
**Gabriela Marques:** meu computador robótico. Mas pegando o ponto da da taxa, o que que penso? Eu acho que assim, hoje acredita tem acreditas tem produtos que eles são produtos que eu vou chamar de entre aspas commodities, né? Vários players do mercado tem os produtos que a gente oferece e a maioria dos nossos clientes eles tendem a olhar o qu taxa. Então são produtos que o cliente vem aqui, ele quer olhar quanto ele vai pagar de parcela, quanto ele vai pagar de taxa.  
   
 

### 00:18:48

   
**Gabriela Marques:** Então eu acho que a gente deveria tentar ter um modelo de vendas e aí incorporando também os nossos agentes que v ajudar aer isso, né, como um canal de venda do produto pra gente tentar ampliar compara que o cliente faz. só qual é a melhor taxa para mim, mas qual é a melhor solução para mim. E aí a gente começa a falar de proposta de valor dos produtos, quais são os diferenciais da Creditas, porque daí eh a gente sai um pouco também dessa questão de taxa. Eu acho que a gente tem que dar pro cliente, obviamente, e termos modelos de precificação paraa taxa ser o mais assertivo possível, com perfil de risco, com o momento que o cliente pensando na saúde financeira dele. Mas eu acho que não só isso. Eu acho que a gente tem que pensar numa forma de vender os nossos produtos que o cliente pense assim, tá? Pode ser que eu pague um pouco mais caro na Acredita, mas poxa, Acreditas tem a melhor solução para mim. Ela tem, sei lá, o produto que é mais adequado, é uma é uma jornada que é mais simplificada, eu vou ter um atendimento personalizado quando eu precisar. Então eu acho que no meio de tudo isso aqui, desses modelos que a gente v construindo, acho que a gente tem que levar parte em considera. M.  
**Renato Zannon:** to n ponto contexto rapidinho que eu acho que a gente tem decis a tomar aquí algumas decisões que explicit que a gente de modo geral a gente decidindo com a nova arquitetura jogar o máximo possível pros backend no sentido de ter dados parciais backs, certo?  
   
 

### 00:20:28

   
**Renato Zannon:** Todas as toda informa que foi informada lá em Persons todo, toda informa da proposta, toda informação do asset, coisa que antes ficava lugares específicos de cada produto, agora vai pras componentes principais. Eh, iso d bastante flexibilidade na ordem que a gente as coisas, né? Porque eu consigo salvar a inflamação doet, sendo que eu precisava dela agora. tudo que a gente sabe. Eh, mas com agentes a gente tem uma possibilidade também de usar a própria janela do contexto do agente para parcialmente lidar com isso, né? Eh, do tipo, mesmo que ten dependcia de ordem entre duas fases, eu consigo falar pro cliente, sei lá, me dar informação da segunda primeira e depois da primeira e a gente aquilo contexto e as coisas ordem que precisa. Então acho que pode até ser uma una estratégia que a gente pode usar para quebrar algumas dependcias mesmo mesmo que sej iner que a gente precisaer do backend usar a própria janela de contexto. tem que ver exatamente como a gente vai lidar coma memória, garantir que usuário ficar frustrado caso volte depois enfim ter uma memória de longo prazo ali para perdido e também a gente backar para todo lugar é mais uma tubo que a gente pode usar aqui, né? A própria e que talvez tire un pouco daquela complexidade que talvez o Ricardo tocando que de camada intermediária, né?  
   
 

### 00:22:00

   
**Renato Zannon:** Porque se a gente usa a própria janela de contexto do agente para conhecer o usuário, preparar essas tarefas que ser resolvidas, talvez aquilo estando ali seja suficiente para gente precisar de camada extra para lidar com isso.  
**Aurelio Saraiva:** só reagir nos animada de contexto porque o agente precisa concluir a etapa, né? Então ele precisa ter para requisito antes de concluir uma etapa, porque essas etapas não se conclu automaticamente, tipo, eu não ten etapa ali que ah, eu já coletei nome, coletei CPF, coletei telefone, e-mail, então vou completar a etapa automaticamente. Isso acaba tendo que vir do do agente, né, ou da interface web que conclui essa essas informaes aquí, né, eh, o único requisito a gente ter que salvar essas informaes aquí, né, a cada momento que pegando nos componentes plataformas, né, porque por contexto de a gente funciona muito bem. Olha, daqu dois dias ele voltou, eu tenho contexto, sei que coletou o nome CPF, mas se ele voltar no canal web, el tem o contexto de janela de agente, eu preciso contexto onde eu vou carregar informa diretamente de tela, né? Eh, mostrando olha, você informora que informe o e-mail e o telefone que faltando, né? Então eu preciso aa jogar os na camada intermediária, nas camadas má básicas de plataforma para conseguir trabalhar múanalidade realmente de fato, né?  
   
 

### 00:23:26

   
**Aurelio Saraiva:** Porque para depender só dos contextos do agente.  
**Renato Zannon:** concordo  
**Ricardo Forcano Garcia:** Amos, disculpen un minuto,  
**Renato Zannon:** isto  
**Ricardo Forcano Garcia:** un minuto.  
**Aurelio Saraiva:** Ah.  
**Thiago Goncalves:** No,  
**Renato Zannon:** comentário ridir rapidinho.  
**Thiago Goncalves:** eso no  
**Renato Zannon:** Meu ponto é que vees tem dados parciais que a gente consegue usar a janela do de contexto para salvar e sei lá renda familiar. Ah, eu sei a minha,  
**Aurelio Saraiva:** Sí.  
**Renato Zannon:** preciso ver com a minha esposa, tá?  
**Aurelio Saraiva:** Pas.  
**Igor Oliveira:** quer seguir nessa mesma linha que eu vou dar uma voltadinha aqui só para ficar um pouco de maluco, tá bom? É só é só um ponto que aproveitar o comentário da Gabi e para reforar um ponto que eu pus no chat que acho que colidea troubrar talvez ano passado a gente comea sobre best action tambo que entrar bastante aquí nesse mundo agente fortalecendo essas jornadas plurais que a gente comentando aquí seja por canal A, B ou por N canais ou indo voltando do do canal de captando informação A, B e C na ordem tal ou na ordem C, B, A, D, sei lá, por se a gente tiver eh a gente investir nesse caminho de decidir qual que melhor a para aquele cliente, dependendo do que tem ou do que faz, de como ele se comporta, a gente pode ter ganhos aquí de conversão, de jornada, de experiência.  
   
 

### 00:25:11

   
**Igor Oliveira:** Eu acho que vai de encontro com essa jornada mais não linear que a gente vem falando aqui, inclusive toca a questão da oferta, produtos, tudo mais para resgatar aquele tempo que eu particularmente ao bastante promissor, mas que a gente acabou engavetando ali por tudo que a gente foi fazer depois. Acho que vale alguma maneira voltar para en algum momento.  
**Ricardo Forcano Garcia:** Tiago, vos quería comentar algo  
**Thiago Goncalves:** Era complementar al trazer o que tava usando na factor,  
**Ricardo Forcano Garcia:** o  
**Thiago Goncalves:** que era algo parecido com usa um troço. Yeah.  
**Ricardo Forcano Garcia:** perfecto. No, voy a conversa. Voy a conversa. Este va a ser un tema que vamos a tener que seguir conversando en las próximos semanas, meses más eh esta primera coma tenemos algunas líneas de traballo, ¿no?, para para ir avanzando. Masuki segundo punto era para porque venimos falando da transforma de software development no de todo o ciclo do software development inclusive temos un squad factory enfocado en eso como todos coñesen más la na verdad todo ciclo también incluye diseño, producto etcétera. a Marcos compartillar con todo team cómo estamos comenzando a progresar en ese rediseño forma de traballar de dos teames de de diseño producto.  
   
 

### 00:26:35

   
**Ricardo Forcano Garcia:** No.  
**Marcos Masuchi:** Vamos lá. Eu vou tentar fazer meio curto até para para dar tempo da gente passar os outros temas da pauta, tá? Mas eh basicamente a gente tá olhando em três, acho que três grandes momentos aquí, tá? O primeiro momento é como que a gente automatiza aesis com as ferramentas que a gente tem hoje, cowork, cloud design, cloud code e tudo mais. O segundo momento que no fundo ele está acontecendo em paralelo esse primeiro momento é é como que como a gente tem colapsado algumas etapas que antes existiam e queas vão existir mais ou antes elas elas estavam muito muito segmentadas em duas pessoas ou duas etapas muito distintas que hoje elas est acontecendo em conjunto e o modelo tr que eu eu vou gastar menos tempo aquí porque a gente a gente desen menos, mas acho que a nossa Nossa visão futura é um modelo onde a gente vai ter eh a produção de o ciclo de desenvolvimento de produto e software 100% agente onde a gente vai ter ali uma orquestra, a gente tem falado sobre isso frentes, uma orquestra e aí você vai ter agentes em paralelo rodando todo o ciclo, tá? Então a gente tá olhando de maneira resumida nesses nessas três formas aí, dando uma mergulhada un pouco maior e tangibilizando un pouco mais como que a gente fazendo hoje na prática.  
   
 

### 00:27:53

   
**Marcos Masuchi:** Eh, vou dar alguns exemplos aquí, né? Então o que que a gente tem buscado muito aqui? A escuta ativa de sinais. Então modelo antigo, trabalho bastante custoso de buscar informação. Hoje não mais. A gente conecta no mix panel, a gente vai conectar no MCP da Bird, a gente vai conectar no head shift que o Thago trabalhando. Então a gente consegue automatizar muito input de usuário para tudo que a gente faz. Então esse é um ponto importante. Dois pontos relevantes. Eu vou explicar algumas coisas em conjunto para salvar tempo aquí. análise de mercado e benchmark super automatizado também. A gente tem feito isso obviamente com as ferramentas que a gente tem. Geração de hipótese é a mesma coisa, né? como é que a gente gera hipótese. E aqui eu vou fazer um parênteses. Tem uma questão transversal aqui que é a criação das skills. Então a gente tem criado algumas skills específicas, não só para produto e nem design, mas isso na acredita como um todo. Então, recentemente a gente cri para pesquisa. Então, a gente pretende para cada uma desses  
**Carolina Gancev:** Mazuk, desculpa, não é para pesquisa, é uma skill de product design para poder fazer o trabalho de product design.  
   
 

### 00:28:49

   
**Marcos Masuchi:** itens  
**Carolina Gancev:** Então tem eh guias práticos ali deísticas de X, guias práticos paraísticas de Y como juntar tudo isso numa prototipação, tá? De pesquisar ser uma skill separada.  
**Marcos Masuchi:** ra. Ah,  
**Carolina Gancev:** Ja.  
**Marcos Masuchi:** boa. Me confundi aquí. A que tinha feito os dois, mas perfeito. Então assim, no fundo a mensagem que a gente tem essas skills transversais que nós estamos aquí exercitando isso também outras frentes, tá? Não só na frente de produto e design e PPMA também. A gente tá construindo uma skill de PPMA, mas a gente trouxe nesse nesse material aqui. Escrita de história gira eh eh requisito de produto. Então toda aquela parte mais de documentação que a gente usa muito giro confluence também a gente tá automatizando. Tem PMS nossos hoje que não estão mais a Malu, por exemplo, de benefícios ela não tá fazendo mais manual faz tempo, tá? Então a gente tá buscando isso. Priorização e holdmap a mesma coisa. Esse é esse é um trabalho que a gente vai automatizar e comunicação do stakeholders. Talvez seja um pouco mais complexo aqui, mas a gente quer buscar também.  
   
 

### 00:29:52

   
**Marcos Masuchi:** Então é uma página muito simples onde mostra que a gente tá buscando automatizar estereis, tá? Quiserem me parar, me parem aí. Na sequência a gente tem toda a parte de design que que acho que ganhou gan mais força aí com a com o próprio cloud design. A gente a gente comeou assim que lançou a fazer testes e alguns protótipos realizados, como por exemplo aquela discussão que teve no BPM de segunda-feira sobre eh portabilidade automática de vínculo, a gente us design para poder prototipar a CJ Tools também. A gente tem feito isso. Então, olhando un pouco na ordem aquí, né, a parte de de pesquisa algo que dá pra gente pra gente automatizar também o trabalho que a gente tem feito hoje dentro dentro do Figma, né? Então a gente vinha refatorando o design system para que fosse legível pelo time de engenharia. E aí quando veio o cloud, o cloud cowork e o cloud design, a gente agora vai usar o mesmo trabalho para que o cowork e o design, que no fundo é tudo a mesma coisa, né? Tudo cloud, ele possa ler o design system dentro do Figma. Então esse é um trabalho que a gente tem a gente tem feito também e acontecendo no no dia a dia. Prototipagem, né?  
   
 

### 00:31:00

   
**Marcos Masuchi:** Como como eu falei, é toda a parte de de handoff pro pro pra engenharia também, tá? Eu vou passar meio rápido aqui. Aí, Carol, depois você volta nesse para dar um pouco mais de cor, tá? Só queria até o final no no material. Então esse esse é o capítulo um, né, que que a gente sumariza nesse slide eh que aquí na tela, onde a gente tem as etapas da forma como a gente conhece hoje e a gente automatizando cada uma delas, né, com temas transversais que são as as produ dos skills. Eh, o que que está acontecendo também paralelo? E esse aqui eu acho que como a gente tem chamado de modelo intermediário, mas no fundo talvez ele esteja acontecendo aqui junto também com o primeiro modelo. Eh, em algumas etapas que a gente tinha aqui como como etapas muito segmentadas, dar um exemplo aquí, por exemplo, a prototipação, né? Prototipa era trabal exclusivo de design. Hoje essa prototipa ela pode acontecer já com produto ou com engenharia. Tem a gente tem visto isso na prática tambumas situaes. Outro tema que a gente quer també estimular, né, que foi foi um próprio estímulo que o que que o Sérgio troue pra gente uma outra reunião, como que a gente prepara para que algumas etapas específicas, por exemplo, imagina que designer monttipo no code design, isso foi feito aluma maneira em conjunto com engenharia, será que poa designer poderia de alguma forma codar também utilizando cloud code?  
   
 

### 00:32:26

   
**Marcos Masuchi:** Então acho que no fundo existe ou poderia dar outro exemplo, uma pessoa de produto também da mesma maneira prototipar que un pouco da provoca cultural que a gente tem feito sobre todas as nossas conversas serem cima de um protótipo ou de um moque a gente ter conversas cada vez mais de cima de de algo para gente terar. Então é etapa dois, onde a gente colapsa algumas algumas funes. E a etapa tr que a gente olha mais pro futuro, essa onde você tem um modelo de agentes rodando em paralelo, agentes autônomos. Cada um desses agentes tem uma tarefa específica como orquestra central. E claro aqui é um modelo mais conceitual porque não sei quanto tempo vai demorar para gente chegar nesse modelo. Não acho que vai ser muito tempo, mas mas é algo que a gente tem feito hoje ainda pelo menos no ciclo aqui de produto e design, tá? Mas eu vou abrir. Eu queria que a Carol me complementasse um pouco para parte de design. Aí eu queria Vai lá, vai lá.  
**Ricardo Forcano Garcia:** No, comentarios, Marcos, porque teño que dealos agora eh e o  
**Marcos Masuchi:** Ah, es verdade.  
**Ricardo Forcano Garcia:** primeiro eh 100% concordo con traballar con prototipados, no debería ser a práctica habitual de todo de diseño de producto, de ter sempre conversas sobre o prototipado, la mesma forma que Aurelio Face hace unos minutos, ¿no?  
   
 

### 00:33:50

   
**Ricardo Forcano Garcia:** Eh, otra cosa es ecodar. No, entonces codar eh vamos a tener que encontrar o punto de equilibrio entre cuando una persona no técnica puede codar y cuando no debería ser o caso, ¿no? Por ejemplo, si v está simplemente facendo una ferramenta para vesmo o para ultime que va a mellorar la productividade, eso acaba envolvendo cierto codar un medio problema debería ser parte de uso diario de cloud code cloud code, etcétera. más no otro extremo. se está traballando en un programa grande que tiene que ver con arquitectura de autoequity y que vamos a mudar eh orquestador que estábamos falando antes, de entrada no no abriría posibilidad de codar a cualquier persoa, no porque no son un tema de codar, no a forma de codar noa eh va a ter una serie de formas de facer que estamos tratando de descobrir ahora mismo con otim de sitamos contexto por ejemplo, de arquitectura de sistema serta para oente, no no solo es ter código funcional, es ter código funcional con los criterios de arquitectura, seguranza, etcétera, ¿no? Eh, bueno, tendemos que ir vendo eh o punto de equilibrio en eso más eu acho que temos ehitos pasos de crecimiento, ti de diseño, de producto na parte inicial de prototipado, de ter conversas certas sobre eso etcétera.  
   
 

### 00:35:18

   
**Ricardo Forcano Garcia:** antes de de la conversa más complexa en otros ámbitos, ¿no? Esa un punto eh otro eh entiendo que ahora mismo estamos pasando sprints de duas semanas e en general  
**Marcos Masuchi:** A gente não tem isso,  
**Ricardo Forcano Garcia:** os más en  
**Marcos Masuchi:** não existe um padrão para pra gente, né? Acho que tem esquadras que trabalham outras em cambias.  
**Ricardo Forcano Garcia:** general en general son dos semanas o tres semanas puedo imaginar, ¿no? en algún momento, conforme hay gente eh vaya desplegando todo este modelo en la parte de software development, en la parte de diseño, la parte de productos, etcétera, será buen eh mudar un poco eh los sprints, ¿no? Eh, porque continuar con sprints de dos semanas o tres semanas va a dejar de ser eficiente cuando estamos acelerando tanto o ciclo de todo, ¿no? Eh, simplemente un tema para tener en la cabeza, ¿no? que a lo largo tiempo vamos mudando para experience de una semana también a configuras audam et no son cosas que vamos a tener que descubrendo que tendría flexibilidad ahora mismo para que cada vaya encontrando o seu camino más también al mismo tiempo ir monitoreando como vamos progresando inicio. Obrigado.  
**Marcos Masuchi:** Boa. Ponto que falar acabei esquecendo que é muito importante, né?  
   
 

### 00:36:49

   
**Marcos Masuchi:** Que que acho que o Ricardo tinha falado em uma outra reunião e a gente tem discutido isso também, né? Como o custo de produzir coisas vai quase a zero, o risco de produzir lixo também aumenta muito, né? Então a gente eh precisa precisa ter uma coradoria e aquela parte inicial de decidir o que vai ser feito precisa ser muito bem feita pra gente equilibrar a velocidade com a qualidade do que a gente fazendo. Mas Carol, quiser dar uma aprofundada bem rápido na parte de design, a gente abre também para para comentários ou outro tema na sequência. C. Tá.  
**Carolina Gancev:** Vamos lá. Puder p slide lá de design, por favor, que eu falo. Eu acho que a principal mudança que a gente vendo aqui, acho que a prototipação com CL de design é ótima e isso vai ajudar a aterrizar bastante as discussões, mas a principal mudança que a gente tá sentindo é com essa questão do design system e o modelo de handoff, né? Acho que muito em breve quando o nosso design system tiver refaturado, só para vocês terem ideia, a gente tá construindo os componentes no código e no no no próprio Figma. Então a gente vai construir no código e o código constrói no Figma, justamente para que a gente possa fazer o handof das E aí quando eu tô falando componente só botão, a gente vai componentizar telas inteiras, né?  
   
 

### 00:37:54

   
**Carolina Gancev:** Que o que a gente chama de templates design system e aí o handoffar a ser feito via código, né? Então não é o designer codando, é o designer dando a ferramenta com o código e e o mano no loop ali de engenharia que vai revisar esse código e implementar, así como as atualizações automáticas também de componentizações e toks e e variantes. A gente pode rodar automatizações que que direto do do da PR no Git a gente atualiza o Figma com a altera do componente que foi feita. Então acho que é o que mais eh na nossa cara o que o que parece que vai mudar bastante o paradigma aqui de como a gente trabalera desde ano passado a gente acelerando com IA muita coisa e agora com cor ficou bem melhor e o X também desde ano passado que a gente criou a Clarita e ela tá dentro do color também que a gente acelerou essa parte. Acho que para agora o maior paradigma nessa forma de handof com código e cria de componentes direto no  
**Igor Oliveira:** Carol,  
**Carolina Gancev:** código  
**Igor Oliveira:** dúvida super rápido. Eh, eh, do código atualiza o Figma ou do Figma atualiza o código ou  
**Carolina Gancev:** as duas coisas eh as duas coisas se retroaliment o Figma a fonte da verdade vai continuar  
**Igor Oliveira:** ambos?  
**Carolina Gancev:** sendo até a gente entender aonde vai atua do Figma.  
   
 

### 00:39:13

   
**Carolina Gancev:** a gente eh a gente tá construindo os componentes no Figma, mas ele via MCP já consegue gerar códigos no Git para que seja atualizado no design system e viceversa se algum deve na hora de codar uma melhoria no componente a o Figma l o git e atualiza o componente dentro do do prio Figma a gente tem um sistema que se retroalimenta via código basicamente Good.  
**Aurelio Saraiva:** Eh, então tem que ver parte de retroalimentar código, tá? Y tambo que tem um ponto que a gente precisa evoluir que componentes compostos, ou seja, né? Muitas vezes o Figma trabalhando ali com elementos básicos, né, de 11. material, tá? Eu tenho bot composi de vários elementos, mas cuando olo a nível de código, peguei todo aquele conjunto de componente transformente único, né? Aí ponto que a gente precisa entender como é que a gente ler do figma para que requer aquele componente inteiro, reaproveite um componente pronto que existe dentro da estrutura. Então é só um ponto pra gente discutir depois aqui, né? Porque senão a gente sempre pegar o Figma, né? Sempre replicar un monte de coisa que poderia ser reaproveitado, né? Aí, se gerando un retrabo maiorí para no no backend, né?  
   
 

### 00:40:38

   
**Aurelio Saraiva:** Frontend.  
**Carolina Gancev:** Mas a gente trabalhando com essa premissa, Aurélio a gente vai criar, é o que o Igor falou aqui no chat,  
**Aurelio Saraiva:** Uhum.  
**Carolina Gancev:** o design atômico. Então a gente criando tanto as pensa a gente fala de anatmico, a gente pensa o menor nível possível ali, que são os átomos que são tipo botões e a gente tamb falar de grandes moléculas como  
**Aurelio Saraiva:** Mhm.  
**Carolina Gancev:** H2O. E aí nessa grande molécula, ela é esse template que você tá falando, essa tela que inclui vários átomos dentro dela. Então essa é a lógica do nosso design system e a gente componentizar esses templates também que a gente chama de módulos às  
**Igor Oliveira:** Sí.  
**Carolina Gancev:** vezes.  
**Aurelio Saraiva:** Mhm.  
**Carolina Gancev:** E aí isso componentizado e est código criado, tá? Então acho que eh o trabal ser a gente criar um novo template a gente retroalimentar no Figma e viceversa, entendeu?  
**Aurelio Saraiva:** Legal. Legal porque eu acho que ahí a gente tem mayor divergencia, né? Porque ve o time des algo, né? E e normalmente o template é criado no momento que codando que encontrei similaridade e transformonente ou seja que pegar agora o que foi virado no código e transformar isso e em elementos por Figma depois,  
   
 

### 00:41:46

   
**Carolina Gancev:** Io esta retroalimentação que a gente vai fazer automático Yeah.  
**Aurelio Saraiva:** né? Sim.  
**Marcos Masuchi:** Olha,  
**Aurelio Saraiva:** Legal.  
**Marcos Masuchi:** até pedi uma ajuda. Era super importante que o time se eles entrarem, eles gerarem algum experimento dentro do do Figma, com os agentes porque eles estão usando ainda. Eles não estão usando porque eles táes tiveram. E aí a gente queria ou se ou algum outro time usasse para gente entender qual quais são  
**Aurelio Saraiva:** No.  
**Marcos Masuchi:** os desafios aquí na prática.  
**Eduardo Maçan:** Sí, si eu posso dar uma uma puxada lá com eles, ver qual que é o primeiro oportunidade de genteer e aí atravessando Aurélio ao que poxa a gente tem ali o lugar a gente estava maisendo componentes agora  
**Carolina Gancev:** Então é que assim ó, qual que é o problema que a gente a gente tem um problema hoje que a gente vai conversando sobre isso agora nós temos três design system para web para consumer facing design system que design que backfice design system web a gente tom decis em janeiro, porque naquele momento foi a melhor decisão que a gente podia tomar com as informações que a gente tin code, cloud cowork, cloud design, a gente precisa ter três design systems porque o próprio cowork traduz as linguagens todas, então eu posso ter un design system único que traduz para várias linguagens que forem necessárias.  
   
 

### 00:43:09

   
**Carolina Gancev:** Então a gente tá am a gente tem uma conversa sobre isso porque o paradigma foi mudado semana passada e aí a gente precisa entender, mas em CJ que a maior oportunidade de desenho, o o nosso design system v falar legado, mas que ele é velho, tá? Porque foi criado ano passado, mas é porque ele não AI readable porque foi criado antes da gente ter toda essa sistemática. O que a gente fazendo é transformando o nosso design system que o consumer face AI readable. Então a gente tá primeiro eh plugando ele numa biblioteca eh da comunidade para que a gente atualiza frequentes e a gente tornando ele ai readable. A gente tá no meio desse processo. Só para vocês terem uma noção, são quase 1000 componentes que a gente tá fazendo usando cloud cover, cloud design, mas a gente tem a limitação dos tokens, a limitação das integrações e tudo mais. Uma vez que isso foi feito, aí sim acho que os testes vão ficar bem interessantes, porque aí a gente vai poder testar em coisas reais. Por enquanto a gente está testando coisas bem pequenas, tá? E aí a conversa de unificar n systems está rolando agora ao que cenas os próximos capítulos aí que a gente vai ter que falar.  
**Aurelio Saraiva:** me incluir Carol pra gente discutir y acompanhar esse ponto.  
   
 

### 00:44:20

   
**Carolina Gancev:** Uhum.  
**Eduardo Maçan:** es detal que o faz sentido inclusive o a separa pros eh ambientes internos e tal,  
**Carolina Gancev:** Eu  
**Eduardo Maçan:** mas tem bastante coisa a olim Yeah.  
**Carolina Gancev:** vou colocar Aurélio am Peç.  
**Marcos Masuchi:** Mas acho que o ponto assim, uma coisa que eu queria que a gente organizasse é um teste do nosso ambiente de design system dentro do Figma nesse novo mundo, entendeu? Com algum agente acordando. Tem algumas questões que a gente controlar que o próprio acesso, né? A Carol cuidando disso também com, né? Como é que a gente cria o acesso? Mas eu acho que a gente precisa ultrapassar essa essa barreira aqui, tá? Mas enfim, é um tema tático, mas eu queria só só fazer esse pedido também.  
**Renato Zannon:** pergunta rápida, na verdade nessa de separa de ambiente interno externo, se a gente conseguir uma boa performance desenvolvendo, usando nosso design system usando a ser que aa justifica a gente ter design systems diferentes ou será que baixaria muito custo a ponto de tal justificar ferramenta interna  
**Carolina Gancev:** Acho que acho que você saiu quando a gente teve essa discussão. Sim, a gente eh semana passada chegou a conclusão que talvez seja melhor ter um design system só, tá?  
   
 

### 00:45:37

   
**Carolina Gancev:** Só que a gente no meio desse processo, até o papo vai acontecer am porque agora as ferramentas de elas traduz as linguagens, né? que eu não preciso ter design diferentes para ambientes diferentes. Eu posso ter um design system único e ele ser aplicado em vários lugares porque a produção vai ser feita automática a gente meio desse processo. Acho que sabemos aa como a gente vai sair dele. Fechamos mais algum ponto.  
**Marcos Masuchi:** Acho que é isso. Tem algum tema rapidinho da pauta que dá pra gente tocar em 2 minutos aí? O Thaago tá  
**Thiago Goncalves:** Eu est aquí.  
**Marcos Masuchi:** aí.  
**Thiago Goncalves:** Eh, bom, só avisando aí, quem quisesse ser voluntário para participar do comitador, a gente vai fazer um racatom de dados na imperson, na próxima imperson com time, o time vai lá para fazer voltado em constru de agalic a genteer eventer hours. Então quem que tiver fim de virar jurado me fala a que para comunicar isso. E hoje eu e o Aurélio e o Mar também batemos um papo aí sobre aquele ponto que a gente discuti ontem na Monfle e de A, só para todo mundo ter contexto, a gente vai trabalar para criar componentes que facilit a constru de MCPs eh das nossas aplices, então estamos vendo como atacaro eh aquí de maneira estruturada.  
   
 

### 00:47:20

   
**Eduardo Maçan:** Eu gostaria, a única coisa, aproveitando que para comunicar aqui para para compartilhar com vocês aqui, eu saio de férias na semana que vem, então vou ficar duas semanas fora, volto no na terça-feira do Imperson, se não me engano. Aí se der tempo, eu até gostaria de participar como do do comitê ali, Thaago, mas eu vou até e aí na naência combinando com todo mundo aqui. Basicamente as pessoas a contatar em princípio os principais vão ser o Ronaldo e o e o Jonatas, tá? Mas eu vou deixar listinha ali de contatos com todo mundo. No meu responsinha que a gente ainda tenha que acertar aquí que vocês queiram me puxar nesses dois dias aquí, né? que sexta feriado aí pode me puxar, a gente combina ali.  
**Thiago Goncalves:** Só aproveitando também sexta-feira, semana que vem eu tô num evento fora ali, devo ficar un pouco mais assim que ter, quarta e quinta, tá pessoal? Mas eu vou tá tá tá respondendo aí trabalhando só de algumas agendas.  
**Marcos Masuchi:** Boa. Fecham então.  
**Eduardo Maçan:** Valeu,  
**Marcos Masuchi:** Valeu,  
**Eduardo Maçan:** gente.  
**Marcos Masuchi:** galera. Falou.  
**Thiago Goncalves:** Vale,  
**Marcos Masuchi:** Yeah.  
   
 

### La transcripción finalizó después de 00:48:35

  

*Esta transcripción editable se ha generado por ordenador y puede contener errores. Los usuarios también pueden cambiar el texto después de que se haya gene
---
title: Refinamiento Técnico del Hub de Propuestas ‣
date: 2026-05-25
datetime_madrid: "2026-05-25 20:04"
datetime_brt: "2026-05-25 15:04"
source: notion-meeting-notes
notion_page_id: 36bed3be185b80b3b07adba383e80ba3
notion_url: "https://app.notion.com/p/36bed3be185b80b3b07adba383e80ba3"
series: Avulsa
type: Discovery técnico
language: ES
topics: [Nova esteira, AutoEquity, Arquitetura, Orquestração]
people: []
has_summary: true
has_transcript: true
transcript_words: 5146
raw: _raw/reunioes/2026-05-25_refinamiento-tecnico-del-hub-de-propuestas/notion-83e80ba3.md
raw_id: reu-2026-05-25-refinamiento-tecnico-del-hub-de-propuest
---

# Refinamiento Técnico del Hub de Propuestas ‣

## Resumo

### Contexto y Propósito del Hub
- El equipo está refinando el desarrollo del Hub, una nueva pantalla centralizada para la jornada del cliente en el proceso de solicitud de crédito
- El Hub dará visibilidad al cliente del estatus de su propuesta y las acciones pendientes, eliminando el retorno directo a la última página visitada
- Actualmente, cuando el cliente abandona la jornada, vuelve a Fallback sin visión consolidada del progreso
- El Hub será el punto de retorno estándar cuando el cliente regrese a la jornada, mostrando un resumen antes de redirigir a donde corresponda
### Fases de Entrega Acordadas
- **Primera entrega:** Enfocada en el estatus de las etapas actuales del perfil oro (documentoscopia, biometría, datos adicionales, llave PIX, contrato)
- **Segunda entrega:** Añadir estatus para nuevas etapas que llegarán en Q2 (visitoría, renta, residencia)
- **Tercera entrega:** Tratamiento de reflujos, implementándose incrementalmente conforme cada componente esté listo en el portal de operaciones
- El equipo decidió quebrar la entrega en múltiples fases para reducir el alcance y entregar valor progresivamente
### Decisiones de Arquitectura Técnica
- El Hub se basará 100% en los sub-recursos "steps" de la Application API, filtrando por execution type "custom" (user steps)
- La estructura será: Customer Journey Web → Widget Hub con su propio BFF → LAP (Lead Application Platform)
- El Customer Journey Web solo renderiza el componente; el widget mismo consulta la información a través de su BFF
- El widget Hub será genérico y reutilizable, independiente del producto específico
- La orquestación de la jornada es responsabilidad del orquestador, no del BFF
### Consideraciones de Frontend y UX
- Flory creó un prototipo basado en el diseño de Raúl que muestra las etapas con estados: "aguardando su acción", "concluida", "pendiente"
- El Hub incluirá un resumen del estatus y un botón "continuar" para que el cliente retome desde donde paró
- Para reflujos, se mostrará un tema diario explicando qué sucedió antes de redirigir al widget correspondiente
- En la primera entrega solo se mostrarán datos básicos (concluido o no), sin todos los detalles de estatus
### Implementación Backend y APIs
- Será necesario crear un filtro nuevo en el endpoint de steps por execution type
- El filtro debería retornar solo el último step del mismo tipo para mostrar en el Hub
- Cada reflujo creará una nueva etapa de usuario (user step) en el orquestador, no modifica etapas existentes
- Si hay múltiples reflujos del mismo tipo (ej: 5 documentoscopias), se mostrarán todas las tareas en el timeline pero el Hub mostrará solo el estatus de la última
### Estrategia de URLs y Deployment
- Cada producto tendrá su controlador de widgets y flujos con links específicos para rastreabilidad
- Customer Journey Web será una aplicación única por BU (Business Unit), no por tipo de operación
- Para AutoEquity, todas las operaciones (First Loan, Top Up, reestructuración) usarán la misma URL
- El LAP debe estar siempre presente en la URL; en su ausencia, el sistema debe resolverlo buscando el lead del usuario
- El BFF construirá los links dinámicamente con base en el tipo de producto
### Reglas de Redireccionamiento
- Después de que el cliente seleccione la oferta y complete el OTP, siempre será redirigido al Hub
- Si está antes del OTP y selección de propuesta, debe ir a la pantalla de propuestas, no al Hub
- Si hay un 401 durante el flujo, se debe validar en qué etapa estaba el cliente antes de redirigir
- Si el cliente vuelve a entrar o su sesión expira, regresa al Hub nuevamente
### Preguntas Abiertas y Riesgos
- Tati necesita validar con el equipo de riesgo si mostrar todos los estatus al cliente podría abrir brechas de seguridad para fraudadores
- Habrá una clasificación para determinar qué información se muestra al usuario o no
- Necesita alinearse con el equipo de Marcelo sobre la estrategia de URLs y deployment para evitar crear aplicaciones aisladas innecesarias
- Para reflujos, se necesitará normalización en motor o back-office para codificar pendencias y rechazos antes de mostrarlos al cliente
### Discusión Adicional sobre Design System
- Al inicio de la reunión se discutió brevemente sobre equipos de UX que pueden abrir PRs automáticamente para actualizar el Design System en código
- Se mencionó la necesidad de que alguien de DEV revise estos PRs y la cuestión de actualizaciones de seguridad en las librerías
### Action Items
- [ ] Tati crear Spike para el frontend del Hub
- [ ] Tati crear tasks para el backend/capa de aplicación
- [ ] Tati hablar con Vitín del equipo de riesgo para validar qué información se puede mostrar al cliente
- [ ] Equipo implementar filtro por execution type en el endpoint de steps
- [ ] Aurelio alinearse con Marcelo sobre estrategia de URLs y deployment
- [ ] Equipo refinar y describir mejor el épico en Confluence con las fases de entrega
- [ ] Equipo definir normalización de códigos de pendencia/rechazo para mostrar al cliente

## Transcrição

Por ejemplo, el propio equipo de UX hace las modificaciones en Figma y ellos abren el PR automáticamente para actualizar el Design System en la biblioteca. ¡Qué genial! ¿Pasó nuestro template de ManoRap o no? No, no, es una LIB. Es una LIB, ah, ok. Es como si fuera una LIB del Design System, solo que gerenciada por el equipo Design. Y ahí solo tiene que ver, es solo una cuestión de tener a alguien de DEV para poder revisar los PR de ellos.
Y ajustar a ver si todo el proceso funciona, si necesitas hacer más ajustes, ¿no? Interesante, Horacio. La idea es que el XD mantenga su propio side system en el código también. Interesante. ¿Pero crees que no podrías abrir a los Devs Front también para hacer esta manutención? Imagínate un Libre allí y la actualización de seguridad.
Ah, creo que sí, en la actualización de seguridad, creo que no solo en la actualización de... Ah, la cambia en DesignSystems debería pegar automáticamente en Figma y replicar en Repository, ¿no? Entendido. Pero después, así, después trato con Diego y con Alan. Yo voy... Bien. Ya que vosotros volteis de vacaciones también. Estaba esperando volver.
Y ahí viene el chico.
Estábamos en la otra sala que antes tuvimos que ir, y luego salimos aquí. Estábamos discutiendo sobre el refinamiento de la Hub. Raúl nos presentó la semana pasada, hicimos un refinamiento más de negocio, entonces ahora sería evoluir para el refinamiento técnico.
pero nos quedaron muchos puntos abiertos, Aurelio, que estábamos discutiendo sobre el formato, el escopo de esta rama. Entonces estaba trasladando más la necesidad de negocio aquí, porque queremos dar visibilidad al cliente del estatus de la propuesta, para que él sepa lo que tiene que hacer, lo que ya hizo. Pero hay mucha cuestión de los refluxos, para que él sepa que se dio algún refluxo y poder tratar ese refluxo de autoservicio.
Así que decidimos romper esta entrega en varias entregas. Hay tres entregas macro aquí, pero la tercera tiene un... Así que la primera entrega de valor que hablamos sería enfocándonos en el estatus de la propuesta de las etapas que tenemos hoy. Por ejemplo, la documentoscopia, la biometría, las que tenemos hoy para el perfil de oro.
La segunda entrega está enfocada en el estatus, pero añadiendo otros estatus que se convertirán en Q2, que son la visitoría, la renda y la residencia. Y la tercera entrega de valor sería aquella... contemplando refluxos, que ahí esa gente puede quebrar en varios pequeños. Entonces, conforme los otros tiempos de los componentes estén trayendo en el portal de operaciones cada componente, vamos viabilizando y tratando el refluxo en la red.
no solo en la rama, sino en el propio componente. Entonces, el equipo de TRUSH trajo documentoscopia, vamos a poner documentoscopia, trajo biometría, pone biometría y así por delante, ¿vale? Y en esta decisión de estas ruedas de entrega de valores, nos reunimos de hoy para reafinar esto primero, esta visión más enfocada en el estatus de la propuesta y las etapas que ya tenemos hoy.
Y con base en eso, la propuesta que Raúl trajo, que es esta que está en la pantalla, ajustamos un poco. No necesitamos tener todos estos datos ahora, que fue un punto que quedó muy abierto en el refinamiento de negocios. ¿No se confundirá para el cliente tener todos estos estatus? Y es un punto muy importante que estoy tratando de validar con el equipo de riesgo. ¿Puedo abrir todo esto para el cliente? ¿No abre la brecha para un fraudador?
Voy a ver esto en paralelo, porque es más relacionado con el refluxo. En la primera entrega hay más datos básicos, como si se ha concluido o no. Vamos a seguir así. ¿Tienes algún punto de esta decisión?
Así que tendremos una clasificación, y esa clasificación va a decir lo que va a ser mostrado para el usuario o no. Claro, después para crear esa lista de clasificación, ahí sí va ligada con el tiempo de riesgo. para saber exactamente dónde tenemos que actuar aquí. Entonces, la mensaje probablemente tendrá, ¿sabes? Esa información de qué está pendiente allí, ¿no? En sí, ¿no? Yo creo que es sólo dónde analizamos eso, ¿no?
Pero un punto, Aurelio, nuestra base que estamos viendo aquí, ¿qué va a disponibilizar el Hub de hecho? Steps de usuario. ¿Cierto? Sí. Entonces, pensando en el escenario que tenemos hoy, que tenemos cinco pasos de usuario. Biometría, documentoscopia, en fin, datos adicionales y picos.
Actualmente no tenemos reflux y no tenemos la posibilidad de solicitar una nueva información para el cliente. Entonces es pendiente y concluido de hecho, porque es una etapa de usuario. Cuando empezamos a evolucionar esto y traer la posibilidad de que el cliente haga alguna operación nuevamente, esto sería una nueva etapa de usuario.
Correcto, es una nueva etapa, la etapa que finalizó, finalizó, y yo voy a crear una nueva etapa de usuario, no sé, documento de usuario.
¿Necesita ser exactamente el mismo nombre? No sé, podemos ver si usa la misma nomenclatura, si usa otra nomenclatura, si usa tal vez algún atributo interno que diga que aquel step es un refluxo. Ahí podemos decidir eso. Pero sí, sería una tarea nueva, siempre.
Entonces, si la persona, el rodón debe ser refluxo. 5 veces que documento de copia, supongo que ya lo dejamos, ¿ok? Tengo 5 tareas de documento de copia en el timeline del cliente.
¿Ficó claro? No, para mí quedó que es con base en 100% en los subrecursos steps de lo application y filtrando el tipo de cliente, si no me engano, algún tipo de contrato que tenemos allí. Fui tarde por mucho el pocasmo.
Bueno, como comentó Tati, hoy no tenemos este flujo, este sería nuestro foco, crear la estructura, crear todo el redireccionamiento, para que cuando el cliente vuelva, siempre vuelva al Hub. A partir de... ya haya seleccionado la propuesta, la oferta en realidad, sólo será redireccionado a esta pantalla de Hub, si seleccionó la oferta y hizo el OTP, si no, caerá de vuelta en esa etapa.
Y si ya está en la jornada, continúa, el frente continúa dirigiendo en las etapas siguientes, pero si entra de nuevo, o vía otro link, o es su sesión de esperar, vuelve a la Hub de nuevo.
Pensando aquí en caso de borda, él está tanto en oferta que recibió un 4-0-1 en oferta, Renato. y nos enviamos el refer al alfa con el link de la hub pero aún no puede ver la hub porque está en oferta Así que tendrá que ser una regla en el 4.0.1 de cuál era la etapa que él estaba antes, ¿sabes?
para saber si va para... ¿Estás muy confuso? Sí, no entendí, disculpa. Está bien. El front-end tiene una inteligencia de, tipo, si el Kong vuelve a 401, le manda a ALF para que haga el login de nuevo, ¿cierto? redirecciona para nuestro login web y ahí pasamos un refer, que es el path para que vuelva después de haber hecho el login, ¿vale?
Hecho después de una cierta etapa, ¿no? Sí, ese es el problema. Hay una regla de negocio de 4.0.1 allí, como si fuera... Va a acoplar una regla allí. Es que no es 2401, en teoría, es de ese redireccionamiento.
Por lo que entiendo, porque siempre tiene que estar logrado para saber cuál es la etapa en la que va a estar. Y en esa etapa tenemos que crear una regla de negocio. antes de OTP y selección de propuesta, tiene que ir a la pantalla de propuestas. Si ya no son esas, va al Hub.
Si.
Es solo ese detalle que tendremos que atentar. No voy a entrar en detalles más técnicos, pero solo atentar a eso. el responso de la página de la aplicación Lua Steps. Guillermo, ¿puedes? Voy a enviar un enlace fácil para que puedas abrirlo.
Porque lo que hablamos aquí, lo que hablé con Orégano, es solo la etapa de usuario, para que sea más visible.
¡Gracias por ver el video!
Puedes, yo iba a pegar más el API Response, este mismo, lo mandé.
Pero puede ser un 1 en la práctica, no hay problema. Pero básicamente las opciones que vamos a mostrar en la Hub es batiendo con la API de los subrecursos Steps. Esa hay que tener alguna de usuario ahí, o Execution...
Es el cucho en Taipeh, ¿no?
Vamos a ver si encontramos alguna aquí. Proposal choice. Execution type. Custom, exacto.
Bueno, tal vez solo necesitamos crear en este endpoint la posibilidad de hacer un filtro por execution type, para que entiendan que hace sentido ya tener un filtro directo en el backend para filtrar esto. ¿Qué piensan ahora? Sí, por seguro. Pero ya no tenemos el RecursioType. Ya tenemos el campo, solo no sé si tenemos el filtro. No, no, no. No tenemos el filtro, creo.
Tenta ahí, Vini, interrogación.
es un cuyo tipo de cliente.
Hola gente, Flory hizo un prototipo, si quieren puedo mostrarlo.
Aparentemente no, si lo escribí bien, execution type, aparentemente. Bueno. Bueno, creo que así, podríamos estar creando ahí cuantos filmes creemos necesarios, ¿no?
Muy bien. Muy bien. Entonces pensando en... ¿Quieres traer algo, Tati? Lo que comentaste. ¿Cómo lo pensaste mejor? Deja que estrese un poco más el escenario V2 aquí. Vota o no, no fíjeme, Avini, por favor.
Bueno, ¿pueden verlo ya? Bueno, ya está. Bueno, vamos a decirlo así, la biometría dio alguna falla en el paso de... en la política de validación de la biometría.
No, no tenemos eso. ¿Cuándo será direccionada la posibilidad de tener una nueva biometría? En algún momento tendremos que tener una regla de negocio para hacer eso. Pero para la visión de Hub, esto sería una etapa de usuario, así que creo que podemos por ahora...
no pensar en ese flujo, pero todos los que tengan reflujos o alguna acción que el usuario va a necesitar hacer, necesitamos, en el orquestador, conseguir identificar y dejar reglas de negocio para crear estas etapas de usuario subsecuentes.
que puede ser de varias formas, va a crear un step de usuario
todos los últimos pasos del usuario y el estado de la tela ¿Por qué? Porque yo puedo tener... Puedo mostrar dos documentos de copia, ¿vale? ¿Hace sentido mostrar el resultado de la primera? No, sólo muestra el estatus de la segunda. Si fue concluida, está pendiente o rechazada.
Inclusive, creo que este tiene un filtro. Retorna solo el último paso del mismo tipo. Y daría para testar esto aquí independiente del restador, ¿no es así? Basta crear un step y debería estar listando ahí, ¿no?
Bien, creo que es lo que hemos hablado. ¿Hay algún punto más que no comentamos aquí? Sí, sobre el honor de esta pantalla, Aurelio. Hemos comentado de ser nosotros mismos, pero crear una pantalla genérica para otros productos. Tiene que saber cuál es el producto que usted quiere validar en el hub y saber direccionar para los links de los widgets finales.
Porque, por ejemplo, cada lead form va a orquestrar sus widgets y sus rotas, ¿no? Entonces, al clicar allí para resolver la pendencia, tendríamos que saber... ¿Cuál es el producto y cuál es el link que debe abrir WeDigit? Entonces, una regla de negocio que estaría dentro del Hub. Eso es lo que pensamos. O también, podemos estresar esto, pero...
Creamos un componente reutilizable en MonoRepo y los productos se implementan entre sí. Son las reglas un poco espalladas allí, pero recordando que siempre estamos mirando a LAP, ¿no? El back-end sería reutilizable, pero el front solo... a template de la tela.
Bueno, Aurelio, no sé si va a dar sentido esto de quedar con CJ Tooth o realmente quedar con nosotros, porque como es algo para... otras más agnósticas, que no son agnósticas, sino que invuelven todas las otras componentes de la escuela de CORE. Estoy pensando.
El sujeto lo usa para herramientas internas, ¿no?
¿No está usando la nueva estructura? Home Ecotech va a necesitar. Ah, pero Home Ecotech es la nueva estructura, ¿no? Sí, es la nueva estructura. ¿Pero alguna va a usar la integración antigua? que ha sido poco consignado. A vos te instala a ti mismo como profesor.
Bueno, no hemos hablado de nada. Tengo un discurso mañana con Malú, pero creo que una hora nos vamos a desnudar y no vamos a conseguir nada así.
el componente debería ser costeño genérico, independiente del producto. Si estoy usando el Customer Journey Web, que es donde vamos a centralizar, inclusive, otro producto después, al final tengo el mismo perf para todas las steps. El perf es el mismo, independiente de las steps.
Si es biometría, debería ser la misma nomenclatura tanto para alto como para rondo. Tal vez mordia libre, tal vez un fragmento del PEF que diga cuál es el producto. Pero en general el PEF es el mismo, ¿no es así Mateo? Yo creo que no. El PF es muy específico para el producto, por ejemplo, voy a dar un ejemplo. Biometría.
¡Nossa! Olvidé nuestro link, ya voy a pegar el final, pero todo lo que es empréstimo barra auto-equity es referenciado a First Loan aquí dentro de auto-equity, ¿sabe? Yo creé esta... tipo así, es un deploy isolado por aplicación, ¿no? Entonces, él hace un proxy reverso para ese link ahí.
Entonces, barra impresión, barra autoact y link con first law. Como cada producto va a tener su controlador de widgets, de fluxo, La idea es que tenga un nuevo link para biometría, un link específico para el producto, porque eso es bueno para la rastreabilidad en el datadog.
Pero yo solo tengo un pedazo de P.E.F.
Dinámico. Eso es lo que quiero decir. O sea, teóricamente, por el tipo de producto que estoy exhibiendo, debería ser capaz de direccionar... para un video de cierto, independientemente de... sabes, acaba siendo genérico. Ah, entiendo tu punto, tipo... Ah, sí, sí, pero...
Tengo que especificar un poco aún, ¿sabes? Voy a intentar enviar una referencia. Sí, te vas a construir los links con base en el producto. Porque así, cuando se bate en el BFF, para construir este componente aquí, él puede traer tanto las tareas como el tipo de producto que estoy usando.
Si es alto, se rompe. Sí, concuerdo. y direccionar para donde va cada componente, podría ser una opción. Además de la B.U., el Auto Home, aún tiene la granularidad del producto dentro de la B.U., que puede ser First Loan, Top Up, Reestructuración. La URL debe ser la misma, independientemente del tipo de operación. Autoext, autoext. No tendremos una URL de top-up.
Inclusive es un buen punto, si hay un punto envolviendo a la nueva estera del nuevo proceso compacta, la URL es la misma. No cambia, independientemente si es alteración de crecimiento, top up, primer top up, cartón de crédito, no importa lo que tenga en tu operación, es la misma para la operación entera, ¿ok? Porra, pero ahí se me quiebra así, oh
En el medio, tío. Entendí. Disculpe, disculpe, tío. Pero es porque si no empezamos a tener... Tío, yo voy a tener dos jornadas diferentes. Esta jornada tiene que ser orquestada por el orquestador, y no por el PES. Entendido. Pero para la mayor parte de estos links reaprovechables en toda la B.U., ¿él siempre va a estar acompañado de la LAP? Porque en un P.E.F. que no tiene la LAP, el sistema tiene que resolverse.
para intentar entender si se trata de un first loan, si se trata de un top-up. No sé si va a haber escenarios que uno puede tener lo mismo para el usuario que está logrado. Tipo, el mismo usuario está con oferta de top-up. o la vamos a inferir por el token del usuario logado. ¿Hoy cómo está la nuestra de First Loan? Cuando llegue a la etapa...
Siempre está la API en el final, si tengo la conversación de una bugada aquí. Siempre va a estar la API. De acuerdo con la API, va a resolver lo que deberías hacer en alteración.
Así que eso se convirtió en una premisa, que la lápida debe estar siempre acompañada en la bebida. En la ausencia de la lápida, el sistema tendría que resolverse por sí mismo, buscar entender... ¿Cuál es el liderazgo para ese usuario? Sí.
Hoy en día tenemos un redireccionamiento... Existe el antiguo, el Lid, el Lid.id, el Aplication.id, hay varios, cada producto crea un nuevo, por eso es que es para utilizar con la lápida. Hoy tenemos un redireccionamiento, entonces él toma la pieza. Así que para cada proceso va a existir este redireccionamiento, pero cada uno...
va a dirigirse a Bezotef y va a traer la lata en caso de que el proceso no se realice con la lata, en caso de que sea un redireccionamiento de comunicación. Después, ¿podemos estresar más la cuestión del link ser único? Porque yo tuve una reunión más temprano con Marcelo, que también está trabajando en la cuestión del top-up.
Nosotros estábamos hablando del direccionamiento y indiqué para él crear un único link para la aplicación de Stop Up, no sabía de esta cuestión.
O sea, cada vez que ponga un nuevo link, una operación nueva, voy a tener que crear un nuevo link, ¿sabes? Porque así, tengo Topap, Topap con adjetivo, Topap sin adjetivo, tengo alteración de crecimiento, tengo Pula Parcela, tengo varias operaciones de reestructuración que puedo estar haciendo.
Si empiezo a fragmentar esto, empiezo a generar un gran problema. Entendido. Pero, aunque tenga un link único, se ve como un deploy isolado, ¿cierto? Generando un link de CloudFlare Workers único. con el mismo deploy, exactamente con la misma uniforme, tanto para top up como para first low, no cambia
El custom journey web está renderizando conforme el lapto está retornando. Si el lapto dice biometría, es biometría, si el lapto dice registración, es registración, si el lapto dice data bancaria, muestra data bancaria. Por eso es que esta jornada es independiente del producto.
El custom journey web no necesitaba ni conocer cuál era el tipo de operación. recibe el estímulo de la API de lo que debería estar haciendo. Por lo tanto, por lo que acabamos haciendo el Customer Journey Web específico para Auto-Acting, es por no saber más detalles de cómo funciona. Pero, teóricamente, podría tener una única aplicación, el Customer Journey Web,
para AutoACT y para HomeACT, y consegurado, podría ser la misma, pero solo no fuimos por ese camino de ser la misma, porque entendimos que sería arriesgado de más por producto. Si, entonces lo que yo entendí... ... de operación, seguimos la misma aplicación.
Sí, lo que estamos estresando es la variación de operación, de subfluxos del mismo producto, por ejemplo, AutoAct, TopUp, hay todo lo que usted ha dicho que yo no conozco los otros fluxos más a fondo, viene y mancha para caramba. Hacer top-up debería ser colocar en el Customer Journey Web un nuevo componente de restitución o de propuesta y configurarlo en el orquestador. Al final, yo tengo el documento de copia y está todo funcionando. El PATH es igual para todo el mundo.
Y la raspabilidad del tipo de operación, la responsabilidad del segmento y de otras operaciones, ¿no? Pensé en isolar por cuestiones de equipo, son otras personas trabajando, pero después podemos estresar esto. Pero puedes trabajar con los packages, de acuerdo con cada uno con su equipo, y una aplicación descentralizadora, como Autoequity, como es hoy. Es que al final va a ser eso.
el custom journey web va a quedar como si fuera un solo team, como si fuera auto-aggregado es auto-aggregado, en el caso del custom journey web es auto-aggregado O sea, yo tengo un equipo y una bebida dedicada a él, y yo tengo a los equipos que son responsables por los componentes. Entonces, yo voy a tener un equipo de Marcelo que va a ser responsable solamente por aquel componente que propone, nada más.
Ah, entendí. El responsable por aquí. Por Widget. Ahora todo el resto es AutoAct. Ah, no estaba claro para mí. Para mí sería el download del TopUp con una aplicación aislada. Claro, ellos tienen influencia sobre el flujo en el orquestador. Ellos pueden decir lo siguiente, ah, ahora con el top-up de vencimiento no quiero que pece documentoscopía. Ahí bien, hay que alinearse con el tipo de orquestación, o Edmola hace un recurso para no tener ahora más documentoscopía como una etapa del flujo.
No, tranquilo, yo sabía que tal vez iba a pasar esa confusión ahí, a partir del momento en que empezamos a poner más, creo que es legal, pero yo sabía que iba a subir una nueva aplicación. Sí, Marcelo ya está pasando por su equipo, tendrá que llamarlo urgente para trocar una idea, Aurelio.
Puedes llamarme y nos alineamos, evitamos que tengas que hacer una reunión y después una otra.
¿Quieren dar una vista al prototipo rápidamente? Por favor, Katy. Creo que es solo para tener una idea. Sigue lo que Raúl diseñó allí, pero es solo para nosotros a nivel de feature, digamos así. ¿Puedo dar un zoom aquí? Si le doy zoom no verán todo, pero aquí él colocó el resumen, su solicitación está lista para comenzar, entonces este es el primer escenario que él…
no hizo nada, así que está aquí documentoscopiando su acción y los demás como pendientes, biometría, datos adicionales, llave PIX y contrato. No necesitaría, creo que estos labellazos aquí, ¿no? Sigue lo que quiera, sigue el layout de Raúl, no tiene que ser así, sigue el layout de Raúl también.
Por ejemplo, si él concluyó una etapa, aparece aquí como concluida, la próxima aguardando y los demás pendientes, y aquí muda en andamento. Bueno, en realidad todos estarían esperando la acción, ¿no? Es solo eso que es diferente. ¿Cuál? Todas. Pero este ya lo hizo. No, bien. Las próximas.
¿Está pendiente? Puede ser. Aquí, son etapas que el usuario puede seleccionar, ¿no? Sí. Hoy está así en el orquestador, por ejemplo. Está bien, puede ser, sí. Porque de ahí hasta pensando en después de a gente querer... Dejar habilitado para el cliente hacer en la orden que él entiende que es mejor, ¿no? Ficar mejor de ese jeito que usted dijo. Y aquí después, dos concluidas, tres concluidas y todo listo.
Déjame ver si hay acción. Ah, está bien. Cuando haces clic aquí, está con una descripción para validar su identidad. No sé cómo es que Raúl lo colocó aquí cuando hay alguna acción. Creo que eso es más para el reflujo, que no se preocupe con eso en esta primera entrega de estatus, porque en el propio componente va a estar explicando lo que necesita ser hecho.
La idea de Raúl es que cuando tengamos un refluxo, antes de ir a Willett que va a resolver esto, vamos a plantear un tema diario que va a explicar lo que sucedió. Si el documento supera la data que limita, cosas del tipo. Y también colocó aquí un botón de continuar. Entonces, para que continúe de donde paró, quedaría aquí arriba el status, la distancia de andamiento, y cuando le hagan clic en continuar,
En vez de aparecer eso, lo pondría en el componente, para hacer donde paró. Pero creo que esa es la idea, no sé si tangibilizó un poco mejor para ustedes.
Vamos a reafinar esta primera entrega de valor.
¿Tenéis la historia del giro aquí? Después, con la grabación, podemos pedirle que lo rompa, ¿no? Matheus tiene hasta un poquito de prompt.
¿Cómo ustedes se acostumbran a hacer? ¿Abren un miro?
Sería una ceremonia nueva, ¿no? ¿Votar o separar en tareas? Primero deberemos discutir el funcionamiento básico de las integraciones, cuál será el back-end que responderá a eso. No sé si ustedes tienen alguna idea. Porque creo que, en la práctica, tal vez lo que Autotext Loans tiene que ofrecer aquí, o la propia aplicación tiene que ofrecer, son estos pasos de usuario, que es aquel filtro que hemos combinado de implementar.
¿Ven alguna otra cosa que tengan en la parte de atrás? CjWeb, CjBFF y LAP.
No tendría el back-end, no. El back-end en el caso sería la propia plataforma de la aplicación. Yo, yo, yo te voy a pedir.
Entonces, el propio componente de WIDGETHUB tiene su propio BFF, que él mismo va a consultar la información en la lápiz para se autoresolver. Entonces, el Customer Journey Web, en realidad, sólo está renderizando el componente y sabe cuándo mostrar el componente, de cierta forma.
Pero como el componente en sí es renderizado, como él toma los pasos, eso está en el widget.
Un saludo.
Creo que podemos comenzar, al menos, las historias técnicas, ¿no? Después vamos aumentando... Vamos profundizando en ellas, pero creo que el macro ya podríamos... y preenchiendo allí en el giro
¿Tenemos el épico ya bien descrito ahí, Tati? ¿Claudio lo actualizó? Sí, actualizó. Es decir, Confluence lo actualizó, el épico ya estaba. ¿Pero será que necesita alguna alteración de acuerdo con lo que hablamos aquí? Creo que son las quebras de entrega de valor. ¿Sólo las quebras? Sí, déjame abrir aquí que ya lo hago.
Podemos basarnos en las frases y definirlas. En Confluence puse las frases, pero básicamente las frasé en dos. en dos con subitens, creo que la primera es la estatus de propósito y la otra es el refluxo, pero en ambas tendrán las fracasiones de lo que es el perfil de oro y de lo que son otros perfiles.
Lo coloqué así para que fuera más simple. Lo que haríamos ahora sería este estatus de la propuesta, etapas para el perfil oro.
Chau, Blue Web, cuéntanos.
No sé si es mi internet o si es el giro que está lento aquí, pero está difícil, ¿eh? No, abrió aquí.
Não, acho que não tá carregando aqui.
¿Quieres que lo comparta aquí? Por favor.
Un placer para ustedes.
Un saludo.
Aquí tengo la descripción, de ahí dejo donde yo puedo colocar las quebras de entrega de valor. Ah, puede ser aquí, fuera del escopo, el escopo del eco. Voy a colocar dentro del escopo 2.
¡Gracias por ver el video!
Un beso.
¡Adiós!
¡Hasta la próxima!
Bueno, ¿quieren pasar por la descripción? Creo que hemos estresado bastante, pero... Voy a pasar rápidamente. Aquí hay... Crear la nueva Hub para centralizar la jornada de Lead en una única página. sabiendo su estatus, y habilitar tratamiento de reflujo. Luego, sustituyo el retorno directo a la última página visitada por una experiencia consolidada que da aulli de visibilidad.
del progreso de la contratación. Entonces, en lugar de volver de donde paró, él es dirigido primero a Hub, para saber el resumen, y de ahí es redirigido a donde paró. Queremos que sea un punto de retorno padrón para la vuelta a la esfera, que quede claro el estatus de la etapa, direccione para la próxima acción y soporte a autoservicios para tratamiento de reflux.
El contexto está dentro de la modernización de la arquitectura, la pieza central que conecta la estera secuencial nueva al tratamiento de refluxo, permitiendo que nadie navegue por la jornada con autonomía. Actualmente, cuando se abandona la esfera, se vuelve a la dirección del sitio. No hay esta visión consolidada del progreso. El reflujo no se puede tratar.
El flujo depende de un flujo orientado por el sistema o atendimiento, sin autoservicios para navegación. Aquí, en realidad, es más que eso. Actualmente, él está yendo para Falbeck. La próxima acción a ser tomada no siempre es explicada. Problemas, no hay contexto, no hay pantalla, el reflujo no tiene un camino claro, difícil de identificar las etapas.
Y aquí es exactamente lo opuesto, tiene esta tela, está repetitivo, ¿no? La próxima acción, el siguiente paso. En caso de reflujo, él va a saber cuál es ese reflujo y va a poder ser direccionado al componente. Aquí hay los estatus que él había puesto, no sé si ha cambiado alguno de ellos. Está esperando su acción.
En análisis, validado, no aprobado y no aprobado cuando hay más de uno y disponible o en breve. Puedes hablar, Mateus. Creo que va a haber otro caso, que es el de estar en la pantalla de oferta. Recibió 4.0.1 allí, quedó mucho tiempo allí, ¿no? Y ahí él no puede ir para el hub. Entonces, creo que al volver a un sitio, él tiene que tener esas quebras, ¿no?
¿Cuál es el cambio? Da un ENTER al retornar al site, ahí va a tener dos quebras. Al retornar al site, si da un ENTER, va a tener dos posibles quebras. en caso de que el usuario esté en la pantalla hasta el ATP todavía.
No haya pasado por avanzado en el ATP, debe retornar a donde paró.
Voy a colocar continuar retornando, mejora. Continuar retornando.
cuando ya tuviera fácilmente avanzado.
Boa Valeu Tchau.
¿Hay un filtro nuevo allí o son solo los pasos? Son los pasos con un filtro nuevo, ¿verdad? Entendido. Tal vez haya alguna condición allí en GraphQL para filtrar una operación específica. Sí, tendría que hacer un ajuste allí y crear una nueva carrera para eso también, al lado del BFF allí, que abstraya esta...
¿Puedes describir, Mati y Mari, lo que básicamente necesitamos?
Estoy pensando que es bastante cosa, por eso volví a Spike y veo tranquilo, veo las cosas de forma lenta, que es bastante cosa.
Bueno, podemos hacerlo así. Creo que es Spike del frente y estos puntos de atrás, de la aplicación. Ya puede venir como Task, creo que no necesita Spike.
Voy creando aquí entonces, voy a crear Spark y la task de la lubricación. Y yo estoy anotando aquí lo que acabamos de hablar, el widget nuevo de la Hub.
Que el owner sería gente, ¿verdad?
Yo voy a hacer una pausa para la próxima, pero yo ya agarré, voy a hablar con Vitín de la cuestión del riesgo, para ver si hay alguna cuestión, ¿está bien, personal? Pero al principio vamos a seguir presentando todas las etapas que ya tenemos. No tendrá... el navegador no tendrá... Pero los otros que tienen la etapa de usuario también, ¿no? De historia, de renda, de evidencia... ¿Cuál sería la etapa de usuario?
Estos son los refluxos, que es la mensaje que el consultor o la política devolvió al cliente. Lo que Orega trajo es que necesitamos tener la normalización, un código, tal vez, no sé si en el motor o no, en el back-office sí, diciendo cuál es la... la pendencia o la rejeición, y lo que vamos a mostrar al cliente.
Si importa ir o ver el negocio aquí, vale la pena, Renato.
Guarda con un nombre y responde con otro. Es muy... Es fraude. No, lo intentamos aquí, lo conseguimos intentar. ¿Puede validar nuevamente? Exactamente. ¡Gracias, gente! Voy a crear las tasks, ya están creadas. Les voy a dejar la descripción. ¡Gracias!
Valeu gente, até mais.

---
title: Caracterización de Decisiones Asistidas para Autoequity ‣
date: 2026-05-28
datetime_madrid: "2026-05-28 18:31"
datetime_brt: "2026-05-28 13:31"
source: notion-meeting-notes
notion_page_id: 36eed3be185b80ed8891ed6dca24e5cb
notion_url: "https://app.notion.com/p/36eed3be185b80ed8891ed6dca24e5cb"
series: Avulsa
type: Discovery técnico
language: ES
topics: [AutoEquity, Backoffice, Data & CRM]
people: []
has_summary: true
has_transcript: true
transcript_words: 4294
raw: _raw/reunioes/2026-05-28_caracterizacion-de-decisiones-asistidas-para-autoequity/notion-ca24e5cb.md
raw_id: reu-2026-05-28-caracterizacion-de-decisiones-asistidas-
---

# Caracterización de Decisiones Asistidas para Autoequity ‣

## Resumo

### Contexto del Proyecto
- El equipo está diseñando un modelo de caracterización (distribución) de decisiones asistidas para Autoequity, similar al sistema ya implementado para Autofin
- La caracterización de decisiones asistidas se enfoca en la distribución de tareas (no propuestas) que requieren intervención humana para decisiones de riesgo
- Las tareas incluyen aprobaciones de vistorías, verificación de documentos, análisis de crédito y otras decisiones que los sistemas automatizados no pueden tomar
### Modelo de Caracterización Propuesto
- El modelo seguirá la misma lógica que Autofin: los TLs hacen el registro de filas en Azure CRM, y CJ Tools consume esta información para exhibirla en el portal de operaciones
- Los analistas solo verán las tareas caracterizadas para su perfil específico (ej: un analista de formalización de Autoequity solo verá tareas de formalización de Autoequity)
- El sistema puede funcionar con modelo de jalado (pull) o empujado (push) de tareas, dependiendo de la implementación
### Perfiles y Responsabilidades
- **TLs de formalización, crédito y BUs comerciales**: tienen acceso a Azure CRM para configurar reglas
- **Analistas de las respectivas áreas**: tienen acceso al portal de operaciones
- **Equipo de formalización**: maneja tareas sin conflicto de interés (vistorías, documentos, análisis de crédito)
- **Equipo de crédito**: toma decisiones de riesgo manuales cuando el proceso automatizado no puede decidir
### Diferencias entre Caracterización de Tareas y Propuestas
- **Caracterización de propuestas (comercial)**: asigna un consultor que acompaña el lead de punta a punta, está comisionado
- **Caracterización de tareas (formalización/crédito)**: distribuye tareas específicas entre múltiples analistas sin conflicto de interés, puede haber diferentes personas para diferentes tareas
- Una propuesta puede tener N analistas de formalización trabajando en diferentes tareas
### Implementación Técnica
- Las tareas están en Lua Application y deben sincronizarse con Azure CRM mediante eventos
- CJ Tools necesita ajustar las APIs ya que el proceso actual es para propuestas, no tareas
- Autofin está conectado a la V0 de Lua Application, mientras que Autoequity usará V1, requiriendo ajustes adicionales
- El permisionamiento en el portal debe configurarse para mostrar solo tareas relevantes a cada perfil
- Azure CRM maneja las tareas como objetos abstractos con tipos y subtipos (propuestas vs tareas)
### Discusión sobre Agentes y Futuro
- Se discutió la posibilidad de usar agentes para distribuir tareas en lugar de Azure CRM
- Por ahora, Azure CRM seguirá siendo el sistema base ya que el equipo no está preparado para una operación completa con agentes
- La visión futura podría incluir un modelo de tareas también para el equipo comercial, pero esto representa un cambio paradigmático grande que no se implementará este año
### Alcance y Prioridades
- **Primera fase**: caracterización de decisiones asistidas para formalización de Autoequity
- **Segunda fase**: caracterización para crédito
- **Fase posterior**: caracterización de propuestas (comercial) se discutirá en otra sesión
- Seguros (insurance) tiene un concepto similar pero no se considerará en este momento
### Timeline
- **Q2**: Inicio de implementación para formalización (cuando los equipos estén creando componentes para las tareas)
- **Q3**: Expansión de público y distribución de tareas
- La caracterización de propuestas (comercial) debe completarse antes del final de Q3
### Ítems de Acción
- [ ] Equipo de CJ Tools: enviar tareas a Azure CRM y crear proceso de jalado/empujado de tareas
- [ ] Equipo de Sales Planning/BU: hacer integración con Azure CRM con apoyo de WebPIC para creación de filas y registro de perfiles
- [ ] Equipo de CJ Tools: configurar permisionamiento en portal de operaciones para mostrar solo tareas relevantes según perfil
- [ ] CJ Tools: garantizar la implementación completa como owner del proyecto (BPICs es parte del proceso pero CJ Tools es responsable del cronograma y entrega)
- [ ] Tati: convocar otra sesión en dos semanas para discutir caracterización de propuestas

## Transcrição

¡Hasta la próxima!
Y ahí está, ¿todo bien? Todo bien, y ahí.
Bueno, esperamos a entrar.
Buenas tardes. ¿Todo bien, Tati? Todo, ¿y ustedes? Todo. Ya abren la cámara, ¿vale?
Gracias.
Vamos a ver quién... Ronaldo llega después. André no va a entrar. Bueno, creo que ya podemos empezar. Siguiente, vamos a hablar de caracterización de decisiones asistidas. Traje un diseño que quería mucho la validación de Aurelio para ver si está haciendo sentido.
¡Ey, Nai! ¿Todo bien?
Buen día, buenas tardes. Buenas tardes.
para que podamos validar algunos conceptos.
El modelo de caracterización que hemos creado para Autofim Básicamente, en Azurro CRM, los TLs hacen el cadastro, esto es un print de internet. Pero ellos hacen un cadastro de las filas, la creación de las filas, el cadastro de las filas y la gestión de las filas allí adentro.
cadastro, cuáles son los TLs, obviamente, quiénes son los analistas que atienden, entonces el propio equipo de BPs o TLs de la B1 hacen eso. Entonces ellos hacen todas estas reglas en Azurro. y el equipo de CJ Tools lo que construimos fue esta integración para consumir lo que es caracterizado en la ZUHR. Entonces, ya consumimos esto de alguna manera y lo exhibimos hoy en Autofin.
Cuando hablamos de caracterización de las decisiones asistidas, no son más propuestas, lo que imagino es que la lógica debería ser la misma. Pero en lugar de tener propuestas en su fila, van a tener tareas que van a consumir. para tener acceso a ellas. ¿Es eso, Aurelio? Sí, es eso. Bueno. ¿Y entonces? ¿Qué veo? Tenemos aquí los perfiles que van a usar Zorro CRM, son los TLS de formalización.
de las BUs comerciales y de crédito. Y quienes tienen acceso al portal de operaciones son los aralistas de las mismas respectivas. ¿Y entonces, cuáles serían las actuaciones, ya para usted, Tati? ¿Cuáles serían las actuaciones que yo veo que fue como que hicimos en alto fin para que nosotros...
¿Quién hace esta creación de las filas junto a Zorro CRM, el cadáver de los TRLs, de los analistas? No es el equipo de CJ Tools. Es el propio PP de la área, o los TLs, es alguien de la propia área. Entonces, debería abrirse un mini proyecto allí junto a WebPIC, que es la oficina que nos ayuda a hacer cosas dentro de Azurro.
para hacer esta creación de estas reglas del cadastro de las personas, la creación de las reglas de cómo va a ser, si va a ser puñado o empujado. Y dentro del portal de operaciones, nosotros solo vamos a consumir eso que ya está creado, tal vez tenga que hacer alguna adaptación.
que es el primer punto aquí, puede ser que haya un efecto, que creemos alguna lógica diferente de lo que ya tenemos, porque lo que ya tenemos fue hecho para propuestas y no para tareas. Y el permisionamiento dentro del portal de, por ejemplo, una lista de formalización de autoequit, él solo puede ver las tareas de...
formalización de autoextra, y así por diante. Y, dependiendo, el último punto que coloqué aquí es, dependiendo del modelo de carterización que fuera implementado para... por ejemplo, AutoEquity, hoy el modelo que creamos para Autofin es de puñada, entonces ya funciona bien, las pantallas funcionan. Pero puede ser que tenga un modelo de empujada o una cuestión híbrida. Dependiendo de eso...
puede ser que JTools tenga que hacer algunas alteraciones en la frontera. Y para ti, Tati, eso fue lo que yo, en los últimos 10 minutos, fui colocando aquí de... Si vamos a seguir con la caracterización, independiente de cuál BU o independiente de si es formalización comercial o crédito, lo que está en amarillo aquí son las actividades que tienen que ser realizadas para suceder.
y sus owners están descritos aquí, y yo quiero abrir para Tati primero y después quiero que digan si faltó algo o si estoy viajando mucho aquí. No, solo no conseguí abrir el micrófono en aquella hora, pero usted ha hablado de que los TL continúen aplicando las reglas. No sé si son los TL o si es otro equipo, y si eso cambiaría.
Estamos caminando por una versión de no querer tener humanos, sino reducir a humanos. Así que estaba pensando un poco en esta lógica. ¿Cuánto no debería ser un equipo de... sales planning, por ejemplo, ¿entendió? Entonces, ellos son los detentores de las reglas y ellos van a tener alguna herramienta de low-code que ellos van a poder parametrizar.
las reglas de cada BU? En este caso podrían ser los TLs o un equipo centralizador de sus planes. Pero no cambiaría, ¿no? No, no cambiaría. Es solo el perfil que va a entrar ahí
de todas las decisiones asistidas, que tiene listando todas las decisiones asistidas. Aquella tela allí, hoy, está buscando una lista crua de todas las decisiones que están asistiendo. La carterización, digamos, mostrar lo que está en la cartera, sería en aquella tela allí.
O sea, en aquella tela que necesitaría ser adaptada para un botón de pujar, una nueva tarea, si fue el caso, mostrar las actividades que solo pertenecen a aquella persona. Sería en esa tela. que necesitaría ser adaptada para su potencial. Hoy estamos haciendo todo, propositalmente. Y ahí va a haber esos recursos, filtrar por producto, filtrar por actividad, y eso va a estar mucho más encima de algunas personas que tienen permisión para hacer eso.
En general, poca gente va a tener permiso para filtrar un producto, filtrar un responsable, entonces va a ser muy difícil liberar para todo el mundo eso. En general, va a acabar siendo un proceso mucho más minimalista y tendrá esos botones de pujar si es necesario.
Yo creo que al final de cuentas, Aurelio, va a ser así. Hombre, yo soy un analista Juanzinho de formalización de autoactos. Debería aparecer para mí aquí en mi pantalla, muy parecido a lo que hicimos en Autofín. Apenas las tareas que fueron caracterizadas para mí en Azur. Si no hay nada que caracterizar para mí, aparece la tela en blanco, porque no hay tareas.
Eso. Eso, ¿no es? Eso.
Ahora, ¿qué es lo que necesitamos resolver? ¿No podemos crear esta regla aquí adentro?
con la consultoría, ellos hacen las mismas reglas. Quiero que todas las tareas de vistoría del Estado de S.P.A. caigan exclusivamente para dos personas. Quiero que todas tus tareas... No podría estar en un orquestador. ...con un carro menor que dos años, que sea de São Paulo... Hay muchas reglas para estar en un orquestador, ¿no? Sí, hay muchos detalles, ¿sabes? Por eso dejamos eso ahí.
y de la autonomía para ellos gerenciar. Sí, sí, podría tener un usuario. Es que no pensamos en cómo tendríamos un agente en el medio del flujo, pero podría ser un consultor llamado agente que nos haga la distribución. Puede ser que no mandemos a Zorro mientras el agente está agenciando. No pensamos en eso, Tati. Pero tenemos que pensar.
Pero para nacer caracterización, ¿no deberíamos pensar cuál es el camino que queremos seguir, si es Zorro mismo o si sería, por ejemplo, esto de Agentes? No, no, no, Zorro va a existir. Independientemente de que tengamos a nosotros. Sí, es así. Podemos até tener un chink, pero no estamos preparados para tomar una operación entera para nosotros.
Perfecto, va a ser un proceso combinado. Aurelio, tengo una pregunta. Hoy, Azorro, pensando en el flujo, hablando de autofín, de propuestas, ¿Cómo que Azorro sabe cuáles son las propuestas que existen? ¿Consumen eso a través de una API? Porque la pregunta siguiente es, ¿de la misma forma van a tener acceso a las tareas?
o si existe un contenedor único así.
y replica eso para las obras de arreglo.
cada alteración de la Long Precaution, la enviamos para allá. Las tareas también están en la Long Precaution, es decir, nada más es de que un evento nuevo que necesita ser consumido. y se ha economizado. Entonces, en ese punto, esa tarea de hacer esa sincronización, está con su objetivo. Entendido. Es exactamente eso que yo...
Esa era mi pregunta. Hay una tarea aquí de nuestro lado, en este punto aquí, que sería el envío de las tareas para Azur, ¿no es así? Sí, crea una tarea para Azur, crea un proceso de pujar una tarea o empujar una tarea, ¿no?
dependiendo de si es virtuoso o no implementar.
Pero esta creación y la empujada de la tarea ya existe, ¿no? No, existe para la propuesta.
A pesar de que el proceso es muy similar, esto va a ser un poco diferente para Zoho, entonces hay que ajustar la llamada, cambiar el API, cambiar lo que ejecutamos dentro del proceso, entonces hay que dar una revisada. Inclusive, hasta la caracterización de alto fin, por más que en parte esté muy parecida, funcionaría.
prácticamente funcionaría para Auto-Equity, pero aún necesita ajustes. ¿Por qué? Porque Autofine está conectada a la V0 de Lua Application, mientras que la nueva estera está conectada a la V1. Así que, aún así, también necesitaría ajustes para la carterización de propósito.
Ok, vamos a ver, yo creo, vamos a ver solo estos puntos amarillos, porque creo que hacen sentido, resumen el escopo. de lo que tiene que ser hecho de carterización en general. ¿Dónde? El equipo de CJ Tools envía... Nosotros vamos a tener que trabajar para enviar estas tareas a Zorro y crear este proceso de pujar y empujar las tareas.
El equipo de Sales Planning de B.U. debería hacer esta integración con Azur con apoyo de WebPIC para la creación de las filas y el registro de los perfiles allí adentro. Y el equipo de CJ Tools, en el ámbito de ZOO, ahora dentro del portal de operaciones, el equipo de CJ Tools tendrá que ver la cuestión del permisionamiento, de solo mostrar tareas de autoequit de formalización para determinado perfil.
etcétera. Entonces, esta es la cuestión del permisionamiento. Y creo que este punto aquí está redundante. Dependiendo del modelo de caracterización puxado o empujado, puede ser que tenemos que hacer alteraciones, que es exactamente esta cuestión de crear un proceso aquí.
Bueno, en una orden cronológica...
El primer punto sería este aquí. Me ayuda ahí, Aurelio. Este que puede ser imparable, ¿cierto?
Sí, podría ser paralela, pero...
Pero el mapeamiento de las filas, la sincronización.
La sincronización de tareas... Está unido aquí, ¿no? Sí, eso tiene que ocurrir, ¿no? Pero así, un equipo de BPIC ya puede planear cuáles son las reglas que quieren utilizar. para ser utilizada en las parametrizaciones junto con WebPipePick. El resto puede ser hecho en la secuencia. Sería exactamente esto aquí, 1 y 2, y después de que estén bien, haremos 1, 2 y 3 de lockdown.
Sí, pero un detalle sólo aquí, Oturi, es que así, ok, hay allí la parte de Tools, hay la parte de PPCs, pero al final, quien es el dueño de la implementación entera es ese de Tools, entonces no es PPCs allí, PPCs es parte del proceso. Este es un punto importante. No podemos... No, CD2 va a hacer esta parte y BP va a hacer aquella parte. No. Quien cobra y quien garante el cronogram, holdmap y todo eso, el entrega es CD2 que garantiza que está todo funcionando. Después de que esté funcionando, o sea, entregó la primera versión, ahí delegamos para BP junto con WebPick para hacer las mudanzas que necesitan.
de la primera track, necesitamos un aumento, claro, y aquí veo que es de este tipo. Está bien. No, pero es muy parecido con lo que hicimos allí en Alto Flux. Sí, con Alto Flux. Y ahí la misma cosa que hay que hacer también para la carterización de propósito.
Pero la caracterización de propuesta ya está bien, ¿verdad? Está bien, pero hay algunas cosas que funcionan parcialmente, pero necesitamos... es como si fuera un proceso de implementación. y hacer que esto funcione. Después de que estuviera funcionando, rodando, bueno, esperamos la finalización de Azure, WebPick y la responsabilidad del equipo de BPS. Y ese mismo proceso, inclusive, Tulio, es así. Toda vez que vamos a implementar un nuevo producto, tenemos que tener algo, ¿sabes?
En ese punto. No es plug and play. Ok, pero ¿por qué estás trasladando este punto de caracterización de propuesta? Por ejemplo, para Autofim ya está funcionando. ¿Quieres decir que tenemos que hacer esto para Autoact también? Sí, tenemos que hacer esto para Autoact también.
Entendido. Pero, ¿qué es más prioritario, Tati, hacer la caracterización de las decisiones asistidas o hacer la caracterización de…? de propuesta.
Déjame pensar, porque para mí es la misma cosa. No, es una tarea. ¿Puedo preguntar? Porque estaba con esta duda. ¿Qué es la caracterización de tarea? ¿De qué estamos hablando? La caracterización de tarea es la distribución de tareas. Es dentro de una propuesta, ¿no? La de la propuesta es como, oh, llegó una propuesta aprobada, va para fulano.
Dentro de esta propuesta tendrán las tareas, ¿no es así? Sí, lo que pasa es que es una propuesta, una caracterización de una propuesta. Aquí es lo que llamamos comercial. Generalmente tenemos a una persona en la operación que acompaña a ese líder de punta a punta. Es una persona que acompaña desde el momento en que está en la biometría, para resolver dudas, sirve de consultor para comprender cuáles son las mejores operaciones, qué es la deuda del cliente, cuáles son las opciones que existen, hasta el momento de cerramiento.
Es decir, es como si fuera tu gerente del banco que está acompañando el proceso. Él es comisionado, así que cobre otras áreas para que su video siga. Él es como tu abogado y tú lo acreditas también. Sí, porque... Inclusive... Es responsabilidad de él mantenerte engañado para que cierres el contrato, ¿no es así? Esa es la diferencia, o sea, sólo que él no es una persona que va a aprobar la VISTOLÍA, ¿sabes? ¿Por qué? Porque él está con un conflicto de interés, él no puede aprobar una VISTOLÍA, él no puede aprobar un interés que quedó en la Grisona, él no puede aprobar una mesa de crédito, ¿por qué?
Porque él está comisionado por eso, entonces es un conflicto de interés. de interés. Para él es muy fácil, si él es el responsable de todo, yo voy a aprobar todo aquí, ¿no? Maldita sea el riesgo, porque yo gano dinero al final del mes, ¿no? Por eso es que tenemos dos equipas. Tenemos el comercial, que vende, y tenemos el equipo de formalización, que está haciendo estas tareas sin conflicto de interés.
Es decir, se pide una tarea de vistoría y se tiene que hacer una aprobación sobre ellas. Y así es. Normalmente, tengo un consultor para una propuesta. Pero cuando hablo de tareas, puedo tener N analistas de formalización para una propuesta. ¿Por qué? Porque Tati es responsable de verificar la vistoría, Erika es responsable del documento, Tullo es responsable de la mesa de crédito. O sea, puedo segregar, porque cada pedacito puede ser un equipo diferente.
Algunas veces puede ser la misma persona. Y en un refluxo, por ejemplo, vamos a decir que, no sé, pasó en una análisis de crédito en la mesa, avanzó y volvió porque hubo una mudanza y pasó de nuevo por la mesa. No necesariamente es la misma persona que hizo la primera análisis de crédito que va a hacer nuevamente.
Ya el consultor no, él es fixo, es siempre él, a menos que alguien pase un transbordo de cartera, transite y se le dé para un otro cliente, él va a seguir conmigo con la misma persona responsable aquí dentro. Creo que solo una provocación, entonces, tiene que ser así, de esta forma. No podríamos hacer el mismo racional de tareas para el comercial, también. Recuerdo que yo y a Tati habíamos hablado durante una época, y nosotros hasta mostramos un protótipo para el equipo comercial.
que hablaban un poco sobre tareas para el comercio. Entonces, va a ser una tarea de enviar documentos. Y entonces el comercio, algún consultor, va a tomar esta tarea y concluir esta tarea de enviar todos los documentos pendientes de aquel cliente. O desengañó después de, no sé cuántos días fuera del...
de autoservicio, abre una tarea para el consultor, el consultor pega y intenta engañar nuevamente a ese cliente. ¿No funcionaría de esta forma también? Creo que Renato provocó, incluso en una conversación, un modelo similar a este. Creo que este es el futuro.
tal vez el futuro que deberíamos arrumar. No sé si podemos casar los tiempos. Porque en el futuro agéntico, tal vez este papel del consultor acompañando todo el lead, punto a punto, pierda un poco de sentido, sea más una actuación puntual. pero es una gran mudanza de paradigma para la operación de hoy. No sé si con el tiempo que tenemos hasta el final del año, si ya estaremos listos para esta vuelta de llave, que cambia todavía la variabilidad de las personas, cambia bastante el modelo de trabajo.
es un problema que no es el de la lideranza, es un problema de todos los analistas que pueden... puede generar muchos problemas para que evites. Entonces así, vamos a tener que... Mexer en dinero complica, ¿no es así? Mexer en dinero, gente, no, no es así. Por eso que yo le dije, tipo, ah, no es la misma cosa, porque era eso que yo y a Ericka estábamos viendo, de, tipo, tener las tareas...
Y entonces lo que veo es si la visión de futuro, que era lo que yo también iba a traer, porque queremos el mínimo humano posible, pero no vamos a llegar a dar agua al vino, va a ser un proceso. Como dijo Aurelio, probablemente no sea ni en este año. No podríamos nacer con la estructura, de este modo que ha dicho Erika, y en este caso, para no impactar esta cuestión comercial,
voy a tener parametrizada la regla de que todas las tareas comerciales son de la misma persona.
Bueno, entonces nos pondríamos una tarea única, más fácil aún, ponemos una tarea única, que es todo esto, que es salud comercial y va a ser para una persona.
Es el concepto, ¿verdad? Sí, es el concepto. Si alguien termina esta tarea, ¿qué sucede? Es extraño. Creo que... Una es la distribución del lead por una persona que va a estar responsable de él y acompañarlo, y otra cosa es la distribución de tareas. Aquí mi opinión, ¿ok?
las decisiones asistidas ya mucho más a la cara de Globo, yo tal vez iniciaría por ella, la distribución. Porque primero va a haber actuación aquí y después la del comercial. Pero yo creo que fue lo que yo dije, así, creo que estoy... La visión de futuro es esta, pero no creo que lleguemos tan rápido como comentó Aurelio. Es una gran mudanza de concepto.
No tuvimos discusiones profundas como con Renato o Ricardo, no sabemos cómo va a evolucionar la cuestión de los agentes de hacer el papel del comercial. Sería antecipado o demasiado intentar prever alguna estructura aquí. y también tener que empujar estas conversaciones para intentar antecipar no sé si va a estar tan claro, porque hoy no podemos tomar ninguna decisión sobre cómo van a ser los agentes.
Las ideas tienen que ser probadas primero, estamos considerando que van a funcionar muy bien, pero puede que estén en medio del camino, o sea mucho mejor, no sé, estamos tomando decisiones con expectativas futuras. Cuando estoy hablando de decisiones asistidas, tenemos el equipo de formalización.
que va a actuar en estas tareas. Una duda de concepto. ¿Vamos a tener un equipo comercial y también un equipo de crédito que va a actuar en tareas? ¿O es solo la formalización que va a tener tareas? ¿También va a haber crédito? ¿Comercial en alto? Creo que no hay. No me acuerdo de ninguna que he oído hablar. En home existe, pero tal vez sea una tarea de CRM. Tenemos que ver si en realidad deberíamos tener este tipo de cosas. A pesar de la dificultad de asistir.
aquí no hay tareas perseguidas
Tenemos tareas como llamar al cliente, enviar un e-mail, subir el documento. Aquí tenemos tareas de decisión de riesgo. Es puramente rígido. Necesito saber si puedo aprobar esa vistoría o no, porque si no, puedo perder una operación. Necesito saber si ese interés es falso o es una fraude. Necesito saber si la renda que el tío colocó en la mesa de crédito hace sentido, si el tío va a poder pagar esa operación.
Entonces, la decisión es basada en el rígido, ¿no es así? Sí, pero también tengo un equipo de crédito que va a... ¿Van a haber tareas del equipo de crédito también, además de la formalización? Sí, porque es una decisión de riesgo, o sea, en algún momento, ¿no? Llego a un punto en nuestro flujo en el que el proceso automatizado no puede tomar una decisión.
No podemos tomar una decisión, y necesitamos involucrar a un humano para tomar una decisión de riesgo manualmente. Es que hablamos mucho de formalización, hoy es un negocio un poco mezclado en AutoEdit. Pero en realidad son dos equipos separados al final del día. Existe el equipo de formalización y el equipo de crédito, a pesar de que están mezclados.
En ROME los papeles son más segregados. Existe una área de formalización, pero no es una área de riesgo. En ROME hay riesgo de crédito, riesgo jurídico y riesgo imobiliario. Tienen las tres áreas de riesgo bien segregadas. que deberíamos hacer este proyecto como un todo de estas actividades que están en amarillo de autoequity.
Y entonces, primero sería esta aquí para el TL de formalización y para la analista de formalización, para crear un 360. Después, cuando quisiéramos la formalización, lo hacemos por crédito. Y bueno, no tengo nada de... ¡Opa! Fue mal aquí, es el de crédito que está... En vez de estar en rojo aquí, el de crédito debería ser comercial.
¿Estamos alineados con respecto a la caracterización de las decisiones asistidas? Necesito resolver otra pregunta. La caracterización de las propuestas va a estar para un segundo momento. Estamos acordados, ¿verdad? Valakawan. Esa fue una de las preguntas, porque solo surgieron dos cosas, ¿verdad? Y sin insistir en la propuesta, una de las preguntas era esta, así que quedará para después. Bien.
Y hay una pregunta que tal vez Aurelio sabe responder. Hoy tenemos la caracterización de propuestas de alto fin en Zorro, ¿verdad? Y para ellos, no importa lo que sea la propuesta o la tarea, es igual para ellos, ¿no es así?
es como si fuera una oportunidad, una abstracción adentro, y adentro de las obras va a haber un tipo, o sea, las tareas, las propuestas, están marcadas allá, pro, type, xpto, de alto fin, y va a tener alto apex también. la decisión de asistir probablemente va a ser llamada tarefa y yo voy a tener un subtipo de historia, cosas así. Entonces, es un constructo de objeto, al final es abstrato.
¡Está! ¡Delicioso!
Tati, déjame contarte rápido. ¿Seguros tienen tareas?
Sí, estábamos discutiendo sobre esto muy temprano.
Estaban evaluando el camino a seguir, y creo que yo incluso manifesté, no sé exactamente el escopo de las tareas, quién ejecuta, este análisis que tenemos aquí. Pero dije que tenemos las decisiones asistidas, que creo que si funcionaran sería bueno aprovechar la misma solución. Pero existe un concepto parecido allí.
Fue muy tarde. Gracias. Creo que lo olvidé.
No, no hay problema. No, está alineada. Esa de formalización y después de oferta. Calma, estoy lembrando. ¿Alguna pregunta para Aurelio? ¿Está bien? ¿Necesita tesoro?
No me acuerdo, perdón. Si me acuerdo, lo digo. La expectativa de estas entregas aquí, cuando intentas recordar, Itachi, ¿es qué? ¿En medio de...? ¿Tiene alguna data? No, calma. El de formalización es Q2, porque los equipos están creando los componentes para tener las tareas para el equipo de formalización.
Ah, no, vamos a comenzar a presentar abajo y todo bien, está como está, ¿no? Sí, eso. Bueno, no hay entonces un plazo, Tulio, creo que es el Q3, cuando estemos hablando de expandir público. Creo que el único punto que es un deadline aquí es la distribución de tareas. Cuando hablamos de distribución comercial,
Esto tiene que ver con la actuación del comercial, porque es la forma en que se organizan hoy. El comercial final del Q3, es el último. Entonces, solo tiene que acabar por ese momento. Yo lo rompería, Tullio. Si hay alguna entrega en el comienzo del Q3, otro año y medio, está en el final.
No, cuando vamos a hablar de caracterización de propuesta, yo pongo otro discurso de este tipo para hablar de caracterización de propuesta. Este fue solo de decisiones insistidas y creo que estamos alineados con relación a Scope. De ahí para adelante va a ser más refinamiento, entendimiento junto a Aurélio, como es que vamos a hacer esto.
Yo creo que tenemos que tener esa data. Es después de que entren y que eléctricos, ¿no? Y garantidor. Creo que tenemos que tener esa data, ¿no? Está bien. Si no, no vamos a esperar. Es que no hemos refinado, ¿no? Estamos en Discovery. Pero creo que después podemos llevar a cabo este asunto, ¿verdad?
Y el foco es el autoactivo. Si el autoactivo está bien, estamos muy alineados aquí, porque seguros no lo vamos a considerar en este momento. Muy bien. Muy bien. Muy bien, gente. Tenemos un juego. Muchas gracias. En breve llamaré a ustedes para que nos hablemos en unas dos semanas de caracterización de propuesta. La cuestión de la edición de las lápices va a estar para el segundo plano, porque nos vamos a enfocar en la caracterización.
Fechou? Obrigado. Valeu.

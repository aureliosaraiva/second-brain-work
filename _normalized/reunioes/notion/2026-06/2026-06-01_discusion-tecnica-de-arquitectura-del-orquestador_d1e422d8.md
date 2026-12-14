---
title: Discusión Técnica de Arquitectura del Orquestador ‣
date: 2026-06-01
datetime_madrid: "2026-06-01 17:04"
datetime_brt: "2026-06-01 12:04"
source: notion-meeting-notes
notion_page_id: 372ed3be185b808abc80c9e2d1e422d8
notion_url: "https://app.notion.com/p/372ed3be185b808abc80c9e2d1e422d8"
series: Avulsa
type: Discovery técnico
language: ES
topics: [Orquestração, Arquitetura, Backoffice, Nova esteira]
people: []
has_summary: true
has_transcript: true
transcript_words: 4149
raw: _raw/reunioes/2026-06-01_discusion-tecnica-de-arquitectura-del-orquestador/notion-d1e422d8.md
raw_id: reu-2026-06-01-discusion-tecnica-de-arquitectura-del-or
---

# Discusión Técnica de Arquitectura del Orquestador ‣

## Resumo

### Contexto de la Reunión
- Reunión técnica para anticipar decisiones sobre las próximas entregas del sistema
- Mati no pudo participar debido a un problema personal
- Objetivo principal: evolucionar la arquitectura y el orquestador para que los pasos sean más claros y los otros equipos puedan entenderlos más fácilmente
- Se discutieron los spikes que están enfocados en la parte simple, sin refluxo todavía
### Flujo de Análisis de la LAPI
- **Creación de tareas de back-office**: Cuando el orquestador crea una tarea de tipo back-office (no necesariamente desde una gray zone), automáticamente se crea un registro de análisis en la LAPI
- La creación de análisis es automática dentro de la LAPI - cada vez que se crea una tarea de tipo back-office pending, se crea una análisis pending también
- La análisis se vincula con el ID del pending para tener referencia
- El contexto de la análisis usa el mismo nombre del step, y el código viene con Step ID y el nombre con Step Type
- La source viene como "interna" automáticamente
- El estatus inicial es "Created" (recién creada, sin ninguna acción todavía)
### Proceso de Atribución y Ejecución
- Cuando el consultor entra en la tarea, puede atribuir la tarea a su nombre
- Al hacer la atribución, el estatus cambia a "Pending" y se empieza a contar la análisis desde ese momento porque ya se sabe quién es el consultor que va a atender
- Esta atribución hoy es manual (tiene un botón), pero podría ser automática vía cartelización
- Al hacer la atribución, se guarda el usuario en el campo assign
### Resultados de Análisis
- El consultor puede aprobar, rechazar o pendenciar la tarea
- Junto con el resultado, se envía motivo y otras informaciones que van en Analytics Group y Observation
- Se persiste quién hizo la análisis, cuál fue el resultado y cuál fue el detalle
- Cuando se aprueba, rechaza o pendencia una tarea, automáticamente la análisis crea un step concluido con el mismo step que la creó
- Quien concluye el step es la propia LAPI, y quien crea la análisis también es la LAPI
- El resultado se replica correctamente como approved, rejected o grizzled para que el orquestador pueda seguir
- Se guarda la referencia del ID de la análisis que originó el resultado
- El motivo declarado por el consultor y los detalles ítem por ítem solo están disponibles dentro de la análisis, no en el step
### Integración con Orquestador
- El orquestador escucha a Gray Zone y crea una tarea de tipo back-office como pending
- El orquestador no va a trabajar más sobre el estatus Gray Zone directamente, sino que entrará esta capa de análisis que deriva a aprobado o rechazado
- Cuando la LAPI completa el back-office, el orquestador escucha de nuevo y sigue el flujo
- El proceso típico: análisis automática verifica algo → envía Gray Zone → orquestador crea back-office como pending → LAPI crea análisis → usuario actúa → LAPI completa back-office con resultado → orquestador continúa
### Proceso de Refluxo (Reflow)
- El refluxo nace cuando el consultor pendencia una tarea, por ejemplo, cuando un documento está desfocado
- Si el documento es rechazado o pendenciado por estar desfocado, se deriva un step en estatus abierto
- En ese caso, se debe crear nuevamente un step de colecta de documento para que el cliente reemplace el documento
- **Desafío importante**: Dejar el refluxo sin facilidad de mantenimiento y principalmente que no sea tratado como un bug en las tareas - el refluxo no es un bug
- La tarea de pendenciar indica al orquestador que hay refluxo
- Técnicamente no hay forma de reabrir una tarea, siempre hay que crear una nueva
- En la terminación puede haber dos pasos del mismo tipo: uno del flujo normal y otro después de una tarea pendenciada
- Sería interesante señalizar para el frontend que es una pendencia, no un envío nuevo
### Especialización y Scope de Tareas
- Las tareas deben estar delimitadas y muy direccionadas: análisis de documentos de identidad, biometría, comprobante de dirección, etc.
- **Principio clave**: No se debe tener una tarea genérica de "análisis de política de contrato"
- Cada tarea solo debe analizar lo que le corresponde - por ejemplo, una tarea de vistoria solo verifica información de vistoria y resultado de política de vistoria
- Una tarea de vistoria no debe analizar si el documento está fraudado o si la biometría coincide - no es su responsabilidad
- El consultor no puede abrir pendencias fuera del scope de su tarea
- **Concepto "API First" / "Menos es más"**: Solo va a mirar lo que tiene que mirar
### Diseño y Modelación
- Siempre es relación 1 a 1 entre análisis y step
- La análisis ya tiene el vínculo con el step, y el resultado de la análisis tiene el vínculo de la análisis
- No todas las acciones de usuario requieren una política ejecutándose - se puede abrir una tarea de back-office directamente
- Es posible solicitar más de un tipo de colecta (por ejemplo, biometría y metroscopía de nuevo), pero cada una es una tarea separada que puede ser concluida por personas diferentes
- La política Big Bang final podría delegar a una tarea de análisis de riesgo, pero esta probablemente sea una tarea final que no tendría que pendenciar
- Se está trabajando en reducir los 900 ítems de refluxo para entenderlos mejor y agruparlos (trabajo de Erika)
- Consideración de diseño: hacer el refluxo como un sub-flow en el orquestador para que sea agnóstico al producto
### Premisas Identificadas
- Todas las etapas de usuario deben estar mapeadas para implementar esta solución correctamente
- Hoy no se tiene biometría como etapa separada
### Action Items
- [ ] Revisar los repositorios de análisis para entender el flujo actual
- [ ] Hacer tests para ver cómo se crean los steps y cómo aprobar y rechazar para ver los steps creados
- [ ] Continuar la discusión la próxima semana (ya que mañana alguien viaja a Teresina y esta semana hay feriado el jueves)
- [ ] Evaluar el diseño del sub-flow para el refluxo en el orquestador

## Transcrição

Un saludo.
19 grados en la calle, aquí adentro están los 14 grados. Aquí no hay 19 ni en mi refrigeradora.
Bueno, yo puse esta agenda, estaba hablando con Marcelino, para que tengamos unas conversaciones técnicas. Anticipando algunas decisiones de las próximas entregas que tenemos. Mati iba a participar y iba a traer un tema, pero... su novia tuvo un problema y no va a poder entrar. Pero voy a grabar aquí. No hay un asunto específico, pero lo que podemos tomar...
¡Gracias!
Estaba buscando aquí. Evolucionó el Miro allí, ¿sabes? Entonces, con las entregas que tenemos para las próximas fases, ¿qué es lo que necesitamos evolucionar? La arquitectura y el orquestador. para que los pasos se vean más claros y tal vez compartamos este documento para que los otros equipos también lo entiendan más fácilmente.
No, este es nuestro, no es nuestro, espérate, este es nuestro.
¡Gracias por ver el video!
¡Oh, Dios mío! Nunca sabía trabajar en un miro, pero hoy lo estoy haciendo de verdad.
Estaba poniendo menos.
Pero creo que es un tema bueno para nosotros pujar aquí, no sé si crees Marcelo, hay los spikes allí, pero ¿crees que vale la pena traer los steps? ¿De refluxo? ¿Para que trajéramos una idea? Refluxo creo que es una buena idea. Esos spikes están enfocados más en la parte simple, que es sin el refluxo todavía.
El Spike, subdividimos, como si fueran ondas, entonces onda 0 está mirando el Spike solo de la parte linda, maravillosa, que es la secuencia, porque ya va a haber cosas de procesamiento o de verificación manual tal vez. Así que eso viene a tocar. Yo lo coloqué más abajo. Después de las actividades, vamos a hacer Spike. Esto va a alimentar otro Spike.
Estoy sin edición, hermano. ¿Sin edición? ¿Cómo así? No, tienes que acceder al borde correcto. Clica encima del borde.
¡Gracias por ver el vídeo!
Y debe abrir el borde correcto. En la época cuando hice una copia, porque imagina, todo el mundo copia para su borde y comienza a desanualizar.
Bueno, a nivel de aplicación, creo que no va a cambiar mucho este board, pero... ¿Puedes dar un duplicador? Cuidado que tú deletes a todo el mundo, ¿verdad? No, lo dupliqué. ¿Seguro? Sí. ¿Dónde lo duplicaste? Aquí. ¡Gracias por ver el video!
¿No? ¿Duplicó? Duplicó, pero... no, más o menos. Este no, los dos son réplicas. ¿Estás viendo allí encima? ¿Tiene una seta?
¡Dios mío! ¡Qué vergüenza que estoy pasando!
Pero en este caso, Renato, no afecta el refluxo, este es solo un diagrama de... Sí, yo solo iba a crear una caja para que pudiéramos empezar a diseñar, era esa mi intención. Ah, beleza.
Sí, entonces realmente estás perdiendo el miedo. Creo que es frame, no es ahí, es más abajo, más abajo del lápiz. Más arriba, ahí, sí. ¡Hasta la próxima! Me eché en un miro.
Bueno...
¿Este? decisores de análisis de la API funcionar.
¿En qué sentido? ¿La estructura? ¿Como los sistemas se comunican? No como los sistemas se comunican. ¿Cómo funciona esta parte de rezonear, crear una tarea? ¿Esta tarea genera una análisis? ¿La análisis genera un step? Vamos a empezar por eso. No quedó muy claro todavía. Yo imaginé a Estep como...
Es que está un poco automático el proceso.
Y para entender el ritmo, hay que empezar por allí, gente.
Y esto es todo por hoy, espero que les haya gustado el vídeo, no olviden suscribirse y darle al botón de la campanita.
¿Está todo muy bien? Sí ¿Qué pasa? Vamos allá. Dentro del orquestador, en algún momento, tendremos una gray zone. No necesariamente necesita ser una gray zone para iniciar una análisis manual. Podría ser algo automático. Podría tener una etapa exclusivamente manual. Entonces, si salgo de una etapa X, automáticamente crearé una etapa de back-office.
No necesariamente es obligatorio una gray zone. El normal es que salgamos directamente de una grey zone, porque quiere derivar de un proceso manual para una tarifa automática y una tarifa manual. Entonces, ¿qué sucede? Cuando el orquestador crea una...
una tarea de tipo Back-Office. ¿Veis? Esto no necesariamente es una análisis. No es lo que hoy es Back-Office. Y cuando esta tarea de Back-Office se crea, automáticamente un registro de análisis se crea en la lápiz. ¿Sabe aquel endpoint nuevo que yo había creado? Alto 5. O sea, vamos a crear una análisis automáticamente que va a estar pendiente de una revisión. Eso es lo que estamos llamando tareas.
Y esto aquí es un proceso automático. Dentro de la LAPI, así que yo creo un PEND, automáticamente crea una análisis. Y esta análisis, inclusive, es vinculada. O sea, yo tomo la ID de este PEND y vinculo en esa análisis para tener referencia. ¿Está bien?
Pero antes de eso, tenemos una tarea automática, ¿no? Generalmente, ¿no? Tenemos una tarea automática que va a rodar esta análisis. Hace la análisis y tal. Opa, Greyzone, ¿no? Entonces, el orquestador escucha a Greyzone y crea este paso de... Crea un paso... no, crea una tarea de tipo percorsi.
Y eso, el pone como pendi una tarea que es de tipo back-office, ¿no? Eso, y ahí dentro de la lab, automáticamente, no es algo que necesita ser hecho, cada vez que yo creo una tarea de tipo back-office, pendi, él crea una análisis pendi también. Esto es automático en el proceso, y ahí él va a llamar, el contexto aquí es el nombre de la tarea, o sea, el nombre de la tarea que si yo tuviera análisis de vistoria manual, no sé, análisis de vistoria de backups. Yo voy a crear una análisis con un contexto que va a usar el mismo nombre de este step.
Por padrón, creamos aquí como Created, o sea, acabo de crear, significa que no tengo ninguna acción sobre ella todavía. el código aquí viene con un Step ID y el nombre viene con un Step Type. ¿Vale? Eso es lo que básicamente sucede. Cada vez que yo creo este Step de tipo Backoffice, él crea esta análisis. Estos otros campos aquí, la Source va a venir interna, automáticamente, y estos otros campos aquí
Ellos no van a existir en este momento, o sea, ellos van a estar nuevos, ¿por qué? Porque voy a tener una tarea que va a estar pendiente, ¿vale? Entonces, el estatus es crear la tarea. Cuando quiere esa tarefa, va a aparecer en la tarefa de Backoffice, o sea, una tarefa de documento PNB. El consultor, cuando entra en esa tarefa,
él puede tener la opción de atribuir la tarea para mí, o sea, él puede, digamos así, ponerle su nombre. Cuando él clica en esta fase de una cartelización, nos mudamos el estatus a PING. Porque ahora sí está pendiente de análisis. Antes yo solo había creado ella. Ahora está pendiente de análisis y yo empiezo a contar análisis a partir de este momento, porque ahora ya sé quién es el consultor que va a atender.
Esta cartelización hoy está manual, tiene un botón, pero podría ser automática vía cartelización. Y cuando hacemos esto, automáticamente hacemos este assign aquí, que salvamos al usuario que acabó de hacer la atribución, o sea, esa tarea ahora está asociada a esa persona.
Cuando la persona, el consultor, va allá y hace las análisis, todo lo que necesita hacer, necesita aprobar o rechazar, aquí no está, pero tiene que perenciar. Entonces, él puede hacer una de estas tres alternativas aquí. Y ahí, bien, junto con el credencial, él va a mandar un motivo, va a mandar algunas otras atribuciones, ¿no? Algunas informaciones interpersonales. Todo eso va aquí dentro de Analytics Group y Observation, ¿no?
Y... Y eso es persistidoría, o sea, quién que hizo la análisis, cuál fue el resultado, cuál fue el paréntesis de ella, para llegar al labio. Cuando hacemos la prueba de Reject o Peniciar de una tarea, el consultor no tiene que hacer nada para seguir. Entonces, automáticamente esta análisis va a crear un step concluido ahora. Va a tomar el mismo step que creó allí, tipo, con el mismo execución type, el mismo específico.
allí el nombre de ella, y él va a crear ahora una tarea que dice Tarea concluida, o Step concluida. Entonces, quien concluye el Step es la propia LAP, y quien crea la análisis es la propia LAP también. Entonces, este proceso también es amarrado allí. ¿Está claro lo de aquí? Solo una pregunta, ¿ustedes dicen que LAPI, que es el responsable, hoy ya está así? Ya, ya está así. Entonces, si usted accede a via Postme,
creó manualmente una step de back-office. Vosotros veréis que, automáticamente, si vosotros pasar a un endpoint de análisis, tendrá una análisis creada. Y si accedéis al endpoint, de aprobar o rechazar la análisis. Voy a abrir aquí para que vean.
Bueno, si ustedes llaman, por ejemplo, el endpoint de Aprove aquí, bien, usted manda aquí a Otanavis, todo lo que necesite hacer, automáticamente este endpoint va a crear un step con el mismo nombre que originó. marcarlo como completado o sea, en este caso automáticamente delegaré por orquestador y orquestador decidirá la siguiente etapa
¿Está claro hasta aquí? Sí, pero él pone el resultado ahí, ¿no? Si es aproved, él también cambia el step para aproved. Sí, sí, él replica como aproved. Sí, él replica correctamente. Da como concluido, pero él dice como aproved, rejected o grizzled. Para el orquestador seguir.
Y ahí él salvo también en la referencia de ID, yo creo, la referencia de código, no recuerdo ahora qué es lo que tiene en este tab. El ID de la análisis que originó aquel resultado, ¿sí? Si quisiéramos saber... cruzar más rápido la información, y yo sé exactamente cuál fue la análisis que tuvo el resultado final. ¿Por qué? Porque ahí sólo va a haber el resultado final. Ahora, si yo quisiera saber por qué
¿Cuál es el motivo? El motivo que el consultor declaró allí, los detalles, ítem por ítem, yo solo lo voy a saber dentro de la análisis. Aesthetics no tiene esa información.
A nivel de orquestador, en esta parte, solo necesita entender el resultado final, como está hoy. En realidad, no va a poder más ignorar a Greyzone. y rechazado, no sé si rechazado o rechazado, vamos a hablar de Greyzone. No va a trabajar más sobre el estatus Greyzone, va a entrar esta camada, que es esta análisis, y ahí va a derivar a un aprobado o rechazado, y el orquestador continúa.
Sí, en lugar de descargar el lead, va a crear una nueva tasa de este tipo. ¡Me cofs!
Y él va a crear una tarea de recorrido. Como pending. Que ahí va a dar inicio a esa análisis que ahora él explicó.
Chao.
Sí, para mí esa parte no había salido. Él iba directo a ignorar, pero necesitaba crear, ¿verdad? Sí, es lo que dije antes de ella, ¿verdad? Lo que estábamos hablando un momento después, pero la primera parte en la orquestadora es eso. Probablemente tendrá una análisis automática. Depende de la modelación, pero generalmente tendrá una análisis automática. Esta análisis automática verifica algo y dice que no puede seguir. Manda Greyzone, el orquestador recibe ese Greyzone.
va allá y crea una back-office como pending, y ahí que Alapi entra aquí y completa ese back-office después que la persona actúe, que puede aprobar y rechazar. La API también escuchará este evento y tendrá que completar el backup con el resultado que el usuario seleccionó.
Y la original también. Y va a completar BackOffice. Step BackOffice. Completa esa análisis que él creó y el Step BackOffice que originó esa análisis. Ok, entonces el orquestador escucha de nuevo y sigue, ¿verdad?
que el oro Jean-Pierre Corbusier es el estado final de ella, está lá.
Aquí creo que entramos en un proceso de...
¿Por qué? Porque dependiendo de la tarea, dependiendo de la situación de la análisis, yo puedo tener una tarea de back-office. que fue derivada como una gray zone también si va a ser gray zone o si podemos poner otro tipo de estatus, no será mi dictador pero yo puedo delegar como si fuese el pendencial
que es, el consultor que hizo la análisis de documentos de la CNH del cliente dijo lo siguiente, mira, yo no puedo, el documento está desfocado, yo no puedo ni decir si es fraude, si no es acepto ni nada. el documento está desfocado, entonces va a marcar la información que el documento fue rejeitado o no fue rejeitado, fue impendenciado por causa que está desfocado.
y eso va a derivar un step que es un status en abierto en este caso vamos a tener que crear nuevamente un step un paso de colecta de documento para el cliente reemplazar nuevamente el documento para que pueda seguir. Ahí entra en el flux nuevamente. Ahí reemplaza el documento, después ronda tal vez una política, si fue el caso, y así por delante.
Ahí es donde nace el refluxo. Ahí es donde nace el refluxo. Ahora, el desafío de eso es cómo dejar este negocio sin facilidad de manutención. y principalmente que no sea tratado como un bug en las tiendas. Este es el punto importante, el refluxo no es un bug.
Como se trata hoy en alto freestyle, ¿no? Exacto. Lo que imaginé mirando cómo funciona el tempo, es que hay la parte del orquestador, ¿no? Imaginé al principio un refluxo, un step como un reflow, pero ahí cambia un poco porque hay una análisis aquí. Solo necesitamos definir este modo para que quede más claro como dijiste. Yo no sé si hay una análisis aquí.
Sí, creo que hay que estar bien direccionado para no quedarse genérico. para evitar que haya una dupla interpretación en este flujo. Creo que si el constructor dijo pendenciar, se acabó el pendenciar. No hay por qué. El constructor es la última palabra. Lo que tenemos de recurso más avanzado es el constructor. Él es mejor que una política. Si él dijo que era para pendenciar, pendenciar y ya era.
¿Caíó el pendente? Vamos a jugar atrás. Entonces, el punto que me pregunto es si vamos a necesitar relacionar. Yo entiendo que es un paso relacionado. Aquí empezamos a tener una conexión con el otro, porque este paso es referente a una tarea, o una o más tareas.
Pero siempre uno para uno, ¿verdad? Sí, siempre uno para uno. ¿Deberíamos tener un cadastro que relacione esto? ¿Cuál es la tarea de Backoffice? ¿Sobre cuál ítem estoy actuando para que hagamos esta abertura?
Y la análisis, ¿no? Sí, la análisis ya tiene ese vínculo. Y el resultado de la análisis tiene el vínculo de la análisis.
Creo que esto de cierta forma va a ser duplicado en la modelación del orquestador, ¿no es así?
Y cuando se da cuenta de que este paso se convirtió en pendenciado, ¡Opa! voy a tener que reabrir el otro. Entonces él sabe directamente que este paso es relacionado con el otro.
Sí, conceptualmente, realmente no existe reabrir, es siempre un nuevo paso, ¿verdad? para que podamos tener alguna señalización que sea una reabertura, o sea, como ustedes saben, para que la organización saiba lidiar correctamente con este escenario.
Pero entonces él va a necesitar, porque entendí que si pendencias eso, quien va a crear el step es el orquestador, entonces ya está sabiendo que es un refluxo. La tarea de pendenciar ya indica al orquestador que hay reflujo. Al principio pensaba en eso, ¿verdad? Pones un reflujo en el test y lo grabas. Pero el punto es cuando tú...
cuando usted necesitaba crear dos estépticas de colecta de documentos por cliente. Entonces, el cliente va a aparecer una estética para él, colecta de documentos, que ya fue concluida, por más que fuese rejetada más adelante. Y ahí se puede tener algún pendenciar que cree nuevamente este tipo de colecta de documentos.
Es decir, ahí en la terminación tendré dos pasos, pero uno ocurrió en el primer flujo normal y el otro ocurrió después de una tarea frecuente y pendenciada. Es que realmente, técnicamente no hay como reabrir una tarea, siempre hay que crear una nueva. El paso allá, alteramos para aquel otro estatus nuevo y queda así.
O ves como una tarea diferente, no un nuevo paso. Es el mismo paso. Sí, creo que es el mismo paso. No complicaría la nueva nomenclatura. Porque eso va a complicar el cruce con el frontend. Sí, entonces va a estar mal, ¿no? Pero lo entendí. Sería interesante para señalar, no tanto para el orquestador, sino para el componente. A veces quiero decir, en el frontend quiero mostrar, mira esto, la pendiente.
No es un envío nuevo que usted no hizo. Hay que demostrar su pendencia.
Bueno, esta análisis siempre deriva a un paso, entonces necesitamos tener la premisa de que todas las acciones de usuario tienen una política ejecutando la parte para ella. No necesito una política, Renato. Puedo tener un orquestador haciendo todo el proceso sin política.
Puedo simplemente, el cliente mandó el documento, yo abro una tarea de feedback office, el cliente hizo biometría, yo abro una tarea de feedback office, así, yo podría crear una tarea de feedback office sin una política. Es verdad, es que estoy mirando mucho a Autoactive, por eso inducí esto, pero si no tienes la tarea automática, esta tarea aquí solo se puede hacer manualmente, es decir, abre directo.
o me voy a mandar directo con una tarjeta manual, no va a haber política rodando, ¿verdad? Sí, no hay OCR para validar un documento, por ejemplo, putz, ya mando directo, ¿verdad?
¿Tenéis algún otro tópico de este tipo? Estaba pensando en entrar un poco más en la orquestadora. Ya no era, pero a ver si comprendí ese flow aquí, si no, puede entrar. Tengo una duda más, esto es rápido. ¿Es posible...? Vamos a solicitar una colección de información de usuario, más de una colección.
más de un tipo de coleta, por ejemplo, estoy analizando alguna pelútica final y quiero derivar la coleta de biometría con metroscopía de nuevo. Entonces entra en un escenario de N, no 1 contra 1. Entra, puede, pero cada modelo es una tarea separada. Inclusive la palabra puede ser concluida por personas diferentes. Pero vamos a pensar que solo tenemos una análisis. Aquí estoy con la cabeza muy en política.
Ese es mi punto.
Hoy tenemos una política final que mira todo. Pero la verdad es que tenemos que dar un paso atrás, comenzar en lo que el usuario nos ofrece y posibilitar, como dijiste. que no necesariamente depende de una política para hacer una análisis de una información que el cliente preenchó. En el caso de biometría, por ejemplo, no tenemos una política directa, solo en el final podemos descubrir algo.
una análisis final, que es de formalización, por ejemplo. Allí él podría crear dos nuevas solicitaciones en una sola, ¿no? Yo, Renato, estoy analizando... o contra la política final, y yo quiero pendenciar dos cosas. Yo quiero pendenciar aquel imán de comprometimiento de enderezo y la biometría de nuevo.
delimitada, o sea, tengo una tarea de análisis de documentos de identidad, tengo una tarea de biohistoría, una tarea de compra de los terrenos, una tarea de interés. Siempre he tenido tareas muy direccionadas y no una tarea de análisis de política de contrato. ¿Por qué? Porque no es una derivación de política de contrato.
Puedo tener una política Big Bang en el final, pero esa política Big Bang en el máximo podría delegar para una decisión final, una tarea de análisis de riesgo. Pero esta análisis de riesgo probablemente sea una tarea final, no tendría que pendenciar. Sí, va el racha. Sí, va el racha, porque ya pasó por las etapas anteriores.
No, perfecto. Y en un punto, lo que necesitamos, de nuevo, como premisa, son todas las etapas de usuario, para que podamos mapear esto cuando implementemos esta solución. Hoy en día no tenemos biometría.
Exacto. Pero creo que el punto de Renato es muy bueno. ¿Vamos a conseguir hacer esto siempre 1 contra 1? Tengo dudas de verlo, Oren. Porque, por ejemplo, recuerdo que está en una conversación fuerte del equipo que está levantando, creo que fue a Erika que está llevando esto.
motivos de refluxo, y hay una planilla que ellos tenían 900 itens de refluxo y ahora están enxugando, no, vamos a reducir esto aquí para entender por qué porque hay algunas cosas duplicadas Ahí hay agrupamiento, por ejemplo, tengo un motivo agrupado por vistoría, documento, renda y eso va a ser un drop-down del pendenciamiento, o sea, dentro de la tarea de documento voy a pendenciar ese documento con uno de esos ítems de motivo de reflujo.
Subtítulos por la comunidad de Amara.org
Sí, pero por ejemplo, la formalización no es un solo ítem, la formalización es como si fuera un golero, él va a pasar un pente fino. Si hay algo extraño aquí, voy a pasar un pente fino. Y mira, tomé este ítem. Y si en la política, por ejemplo, de repente no tomó y él vio.
Necesito ajustar la política, ¿no podría pendenciar más de un ítem? Sólo puede pendenciar un ítem, por ejemplo, si la persona... Es que cambia mucho la forma como...
solamente información de vistoría y tal vez el resultado de la política de vistoría. No va a analizar informaciones de si el documento del cliente está fraudado. No va a analizar si la biomedia del cliente parte con la foto. No es responsabilidad de ella.
No es escopo de ella resolverlo. punto de verificar si la mistería parte con las informaciones que están allí y nada más. O sea, si ella concluye aquella tarea, paga la próxima. No significa que no podamos tener a la misma persona actuando en varias tareas.
Sobre el documento, el documento, ¿no es así? ¿Quién va a decidir si las cosas salen o no? Es la política final o es el orquestador, ¿no es así? El personal aprobó la vistoria, aprobó el documento, aprobó la renda, sigue el flujo. Entiendo. Tira un poco del viaje también, ¿no? Ah, ¿será que es fraude, no sé qué? Acabo até tendenciando...
Porque así, nada impide que la persona, por ejemplo, yo estoy analizando la vistoría, ahí ella está mirando algunas informaciones allí, quiere saber si el vehículo está batiendo con el propietario. Sí, ella puede ir a las políticas que ejecutó otras análisis, ella puede complementar, buscar más información en la análisis, tranquilamente.
Pero ella no puede llegar allí y decir, mira, el nombre de la persona no está batiendo nuevamente aquí. No es motivo para ella decir lo siguiente, mira, comercial, abre una pendencia para colectar el documento del cliente nuevamente. No, ella solo tiene que, en este caso, rechazar el documento de vistoría porque no bate con un documento.
Ella no puede abrir una pendencia para colectar un documento que es fuera del escopo de aquella tarea. de documento, y no una análisis de todo, ¿no? Exacto, porque si no, no da certo, ¿no? No, no da certo, es muy complicado, inclusive el modelo que está siendo propuesto aquí, ¿no?
Yo podría tener un equipo especializado en esto. No necesito tener un equipo de formalización. Y en el final siempre se llama formalización, pero no es formalización. La única cosa que la formalización hace es analizar el contrato final de la última política.
Deberían ser ellos. Es por eso que les llamo goleros, ellos miran todo, intentan analizar todo.
Ese es un buen punto para recordar este punto de nosotros, de ser el A.R. First. Menos es más, solo va a mirar lo que tiene que mirar. Solo va a mirar lo que tiene que mirar. Bueno, le voy a pedir disculpas, pero tenemos una agenda de 1 y medio y necesito salir porque si no no consigo almorzar.
Marcelino, ¿crees que continuaremos la semana que viene? ¿O crees que pujamos para esta semana? Intenté imaginar con... Había hablado de un tema aquí, ¿no? Acabamos no... Es que mañana no voy a estar, voy a tener que ir a Terezina. Esta semana creo que va a haber quinta, también es feriado, ¿no? ¡Uy, es verdad!
Creo que podemos dejarlo para la próxima. ¿Alguna cosa manda síncronizado? Porque yo estaba pensando en el orquestador y no en el fluto diseñado. Hacer como si fuera un sub-flow. para el reflujo, ¿sabes? Algo en ese sentido. Porque ahí se agnóstica el producto, ¿verdad? Se agnóstica el producto y no necesariamente... En verdad es más en el diseño, porque no sabe cuándo tendrá el reflujo, ese es el punto.
Pero después vamos a entrar en detalle. Vale, así es, lo que recomiendo para ti es dar una vista en los repostos de análisis y ya está.
Hagan los test para que vean como se crean los steps y se pueden aprobar y rechazar y ver los steps que han creado. Было, ótimo.

---
title: Reunião ‣
date: 2026-06-01
datetime_madrid: "2026-06-01 14:35"
datetime_brt: "2026-06-01 09:35"
source: notion-meeting-notes
notion_page_id: 372ed3be185b8057b0cdc717bb7c1b2a
notion_url: "https://app.notion.com/p/372ed3be185b8057b0cdc717bb7c1b2a"
series: Avulsa
type: Discovery técnico
language: ES
topics: [IA & Agentes, Backoffice, Arquitetura, MCP]
people: []
has_summary: true
has_transcript: true
transcript_words: 3371
raw: _raw/reunioes/2026-06-01_reuniao/notion-bb7c1b2a.md
raw_id: reu-2026-06-01-reuniao-2
---

# Reunião ‣

## Resumo

### Ítems de Acción
- [ ] Reunión programada con María la próxima semana para revisar la solución
- [ ] Subir agentes 4 y 5 a producción esta semana en modo shadow
- [ ] Aurelio discutir con Edu sobre el uso de RDA como punto central de colecta de datos en lugar de CRIVO
- [ ] Alinear roadmaps entre equipos para evitar duplicación de esfuerzos
- [ ] Continuar validación de modelos y métricas de confianza de agentes
### Contexto del Proyecto
- La Factory de Back-Office busca automatizar tareas de formalización en Acreditas, reduciendo el tiempo de procesamiento de \~2 días a horas para competir con el mercado
- Actualmente los analistas realizan múltiples funciones manuales: análisis de documentos, cruce de datos con ficha, validación de políticas de CRIVO, análisis de historial, etc.
- El objetivo es orquestar esta carga de trabajo entre agentes especialistas para generar outputs automatizados
- Existe un plazo agresivo para lograr impacto real en el proceso de formalización
### Arquitectura Técnica Propuesta
- **Flujo de integración**: CRM Bridge escucha eventos de LAPI para capturar leads en la etapa de underwriting antes de enviarlos a Zorro
- **Desacoplamiento**: SQS se utiliza para desacoplar el flujo entre CRM Bridge y la capa de back-office
- **Control de estado**: Tabla principal para gestionar el estado de la automatización (iniciado, procesando, cancelado, etc.)
- **Obtención de datos**: Consulta a APIs de Autofin (trust para biometría, documentos, inspección) para obtener inputs necesarios para los agentes
- **Orquestación**: Se está considerando Temporal para orquestar las llamadas a agentes de forma determinística, especialmente para workflows largos que pueden durar días
- **Implementación actual**: En paralelo se usa N8N (low-code) para tener políticas en producción rápidamente mientras se desarrolla la solución con Temporal
### Agentes Especialistas y MCPs
- **Agente CNH**: Valida datos de CNH comparándolos con la ficha según criterios del prompter, consulta servicio de documentos
- **Agente Comprobante de Domicilio**: Analiza comprobante de domicilio con capacidad de OCR, detección de fraude, consulta a memorias
- **Agente CRIVO**: Evalúa el output de las políticas de CRIVO según criterios del analista
- **Agente Vistoría**: Analiza datos de Autovish y fotos del vehículo que ahora se persisten en el servicio de Inspection
- **Agente Débitos Vehiculares**: Consulta débitos del vehículo usando ZAPEI como proveedor
- Cada agente tiene MCPs expuestos para consultar servicios de la plataforma
- Los agentes están implementados como proyectos en Langflow que exponen APIs
### Contrato de Salida y Análisis
- Contrato de salida estandarizado para todos los agentes con estructura fija: ID del agente, nivel de confianza, riesgo, reasoning, logs, y metadatos mutables específicos
- Los resultados se persisten en base de datos histórica de ejecución
- Equipo de Analytics trabaja con mesa de formalización para examinar curación de cada agente comparado con lo que diría una analista senior
- Agente decisor final recibe los outputs de todos los agentes especialistas y determina aprobación, negación o transborda
- Actualmente agentes están en producción en modo shadow, capturando datos antes de Zorro para análisis
### Sinergias y Alineamiento con Core Components
- Aurelio identificó múltiples overlaps con el equipo de Core Components (Ronaldo y Lucas), particularmente en análisis de comprobante de residencia y CNH
- Core Components está enfocado en visión estratégica de experiencia embedada en flujo, mientras que Factory se enfoca en tareas de formalización
- Existe potencial futuro para reducir dependencia de proveedores externos si la curación de agentes es buena y se construyen datasets propios
- Ambas soluciones son complementarias: siempre habrá fallback a humanos independientemente de los agentes
- Los nombres de componentes son similares pero las finalidades son diferentes
### Consideraciones de Arquitectura y Modernización
- Aurelio enfatizó que con la modernización, el lugar donde habitan las tareas de formalización cambiará completamente, afectando dónde se colectan y almacenan datos
- Las tareas de "grey zone" donde políticas no pueden decidir deberían derivarse a back-office sin distinción entre humano o agente
- **Recomendación clave de Aurelio**: Enfocar esfuerzos en hacer funcionar los agentes (el "miolo") que deberían ser agnósticos a la solución, con inputs y outputs claros, en lugar de construir arquitectura completa que probablemente deba rehacerse
- Los agentes son replicables para AutoEquity, pero los tools/MCPs tendrán que ser diferentes por las fuentes de datos distintas
- La prioridad en esta fase es validar la idea, el modelo y la confiabilidad antes de crear solución escalable
### Discusión sobre CRIVO y Colecta de Datos
- CRIVO debería usarse solo para decisiones de políticas, no como data collector
- Para colecta de datos se debería usar RDA en lugar de CRIVO
- Existe una cultura actual de poner todo en CRIVO, incluyendo cosas que solo son pass-through sin decisión, lo que genera confusión sobre responsabilidades cuando hay fallos
- Se necesita estandarizar qué debe ir en cada componente
- En la nueva estructura de AutoEquity ya no se usa CRIVO para colectar datos, solo para decisiones
### Desafíos Técnicos y Próximos Pasos
- El desafío principal es hacer funcionar los agentes y disponibilizar los MCPs necesarios para las decisiones
- Se requiere balance entre "hacer funcionar" y mantener control sobre el flujo
- N8N (low-code) presenta problemas para workflows largos, manejo de reintentos y fallos de agentes específicos
- Se considera implementar capa de orchestrator propia con Temporal para control determinístico, aunque esto requiere más tiempo
- Temporal Cloud está contratado pero también es open source y podría auto-hospedarse si es necesario
- Los procesos manuales actuales incluyen abrir Google Maps para verificar geolocalización, revisar fotos, etc., que la solución busca automatizar

## Transcrição

La idea es que vayan a ver un poco de la solución, de lo que estáis trabajando.
Un poco de contexto en sí, ¿tá? Tenemos una conversación ahí, ¿tá? María está sabiendo que es la semana que viene, ¿tá? Pero estoy antecipando algunas conversaciones aquí, principalmente cómo es que vamos a conectar esto con las estructuras después de modernización, ¿tá?
Y los otros componentes de la plataforma. Y hasta mismo, ¿tá? Como estoy teniendo una estoy teniendo una conversación ahí con Seyo, con Apache CX, ¿tá? Y con BackOffice, estoy viendo cosas que tal vez, un poco más en detalle que tal vez no vamos a conseguir ver en la semana que viene, ¿tá?
Subtítulos realizados por la comunidad de Amara.org Yo ya consigo ver overlaps y duplicidad también. No hay nada específico, quería que pudieras mostrar lo que tienes. Bueno, solo para dar el contexto de nuestro equipo y lo que resolve. Bueno, esta Factory de BackOffice visa automatizar tareas de BackOffice de Acreditas hoy.
Me corrí si estaba hablando mal, María, pero es una media de dos días para que el lítico pase por el proceso de formalización. Y eso, contra los competidores del mercado, que generalmente es en el mismo día, en algunas horas, acabamos... para atrás justamente por eso. Entonces, hoy un analista hace muchas funciones, por ejemplo, analizar documentos, batir documentos con datos de ficha,
mirar la política de Krivo, analizar con base en algunos criterios, mirar la historia, etc. Entonces, la idea es que tomemos toda esta carga de analista y la orquesta, y nos dirigimos a especialistas para... para tener estos outputs aquí. Yo hice un diseño, un rascuño así, para intentar mostrar mejor aquí para usted. Voy a compartir la tela aquí para explicar el flujo en un nivel más técnico, ¿ok?
está examinando la solución, pero ustedes están viendo mi pantalla, ¿verdad? Aquí el diseño del escalidor. Sí. Está bien. El CRI es el mismo que usamos para conectar con el CRI. Exacto, exacto. Entonces, ok. Hay este servicio de CRM Bridge, es exactamente lo que dijiste, que hoy manda a Azorro, que caracteriza. Básicamente, creo que ya lo sabes, pero ellos escuchan los eventos de la LAPI.
O sea, yo puedo saber cuándo una lápiz llegó a ese paso de underwriting, que sería la formalización, a una etapa específica. Entonces, la idea es, hoy queremos... capturar este lead un momento antes de enviarlo a Zorro. Continuamos enviando a Zorro, pero queremos que nuestra automación rode para justamente generar insumos y que podamos ir evolucionando nuestros agentes.
Así que vamos a poner en lo que llegó un lead en CRM Bridge, en formalización. Vamos a tener un SQS que desacopla allí, en el caso de que nuestro Flux va a escuchar. Todo esto, todavía estamos en proceso de... Desenvolvimiento barra refinamiento. Estamos más avanzados en el proceso de abajo, pero ya lo muestro para ustedes. Y, bueno, cuando llegamos a nuestra camada de back-office, nuestro servicio, nuestra infraestructura...
pensé que tendríamos algunas tablas aquí para lidiar con nuestro flujo. Es una tabla principal de estado, entonces tendremos el lead allí donde tendremos el estado de nuestro automático, si se inició, si ya fue inicializado, si se está procesando. cancelado, en fin, es más un control de estado en nuestra automación y a partir de que llegue a nuestra automación, ¿cuál es la idea? Vamos a obtener los datos de Lydia en la plataforma, plataforma no lo digo solo, digo las API de Autofin.
Yo digo, por ejemplo, trust, para pegar dados de biometría, etcétera. ¿Por qué es que a gente precisa de ese punto? Aquí, todo lo que a gente va a pegar va a ser los inputs que van a ser utilizados en los agentes especialistas en bajo. Así que vamos a necesitar tomar estos datos de plataforma, de una manera general, y luego vamos a orquestar aquí la llamada de estos agentes. Llegué a conversar contigo en relación al temporal.
porque justamente resuelve aquí un punto muy específico que es la orquestación de estos agentes, basado en una orden determinística y que podemos controlar los workflows, dejar Por ejemplo, tendremos algunos casos un poco más adelante, que no estamos mirando ahora, que tendremos un workflow que tendremos que pendenciar un lead para poner un rastreador. Y eso puede llevar algunos días. Vamos a dejar aquel workflow durmiendo para después recibir una respuesta, en fin.
Entonces, yo consideré usar el temporal por mis investigaciones, porque él resuelve justamente es el problema principal que tenemos de esta orquestación, de este flujo. Pero entrando un poco en los detalles de lo que son los agentes especialistas que pensamos hoy.
tendremos agentes para cada tarea que el analista de formalización haga hoy. Entonces tendremos un agente de la CNH que básicamente verá los datos de la CNH y compara con los de la ficha basada en los criterios del prompter que las chicas conocen mejor que yo.
Y es bueno también explicar que cada agente aquí va a tener MCPs que están expuestos en nuestra camada también, que consultan, por ejemplo, el de CNH y el de Comprobante de Enderezo. Ellos van a consultar el servicio de documentos, de plataforma. Así que básicamente el de CNH va a mirar los datos de CNH, hacer un cross-checking, etc. El de enderezo, la misma cosa. Va a mirar el comprobante de enderezo con base en los criterios que el analista de formalización tiene hoy.
que va a juzgar bien, el del CRIVU va a mirar el output de las políticas del CRIVU también y va a mirar, basado en los criterios del analista, si está bien o no. Vamos a mirar los datos de la vistería de Autovish. Hoy, la parte que usamos para Autofim es Autovish. Estamos en el proceso de, en el servicio de Inspection, persistir las fotos que nos envían.
Anteriormente ellos no disponían estas fotos, ahora ellos las disponen. Entonces, nosotros vamos a tener un MCP para consultar la inspección y la inspección nos va a traer las fotos. Y también tendremos un agente que consultará los débitos del vehículo y para eso usaremos también a ZAPEI, que es un parcero nuestro que retorna los datos de los débitos de este vehículo.
No estoy viendo la pantalla, pero puedes hablar. Déjame hablar aquí. Ahora, Aurelio, fui yo quien provocó mucho Mazu que quería hacer esta reunión de alineamientos y sinergias, porque hay muchas cosas que sé que tienen correlación con Core Components.
Estoy hablando con Ronaldo y con Lucas sobre esto. Uno de los ejemplos es el análisis del comprobante de residencia. Sabía que estaba allí en su backlog, y ya estamos haciendo una solución que una vez que tenga la imagen o el archivo PDF, puede hacer el OCR, puede verificar si hay fraude, en fin, percibe los datos, la idea es consultar memorias y cosas del tipo.
al mismo tiempo que la misma cosa sin H, de la expresión también. Entonces, ¿qué es lo que hablé con Ronaldo para evitar el overlap en este primer momento, mientras aún no estamos? con los roadmaps casados. Ellos dijeron que están mirando mucho hacia el frente, para la experiencia de, una vez que yo coloqué embutido o embedado allí en el flujo, la autovisual, por ejemplo, y la análisis que está haciendo el agente para que podamos aprovecharnos de nuevo.
mirando mucho para una visión estratégica de lo que creen. Y entonces, ir un poco más adelante, tal vez en el futuro, como la curacia de los agentes está siendo buena, y vamos a hacer memorias, y estamos estudiando la parte de hacer el dataset, principalmente por cuestión de fraude.
tal vez pueda, hasta en el futuro, no necesitar algunos proveedores, dependiendo del costo y el desempeño, cómo vamos evolucionando. Por ejemplo, la inspección de vistoría. Hoy solo uso el proveedor. para tener las fotos, pero toda la análisis está aquí por detrás. ¿Será que en el futuro necesitaría tener las fotos hechas por un proveedor? ¿Ya debería conseguir ingresar la solución aquí adentro de casa?
En fin, parece que tenemos mucha sinergia con Core Components y esta modernización de la arquitectura.
El foco está en crear las tareas de formalización enfocadas a las personas, ¿sabes? Porque, independientemente de que tengamos a nosotros, siempre tendremos fallback para la humanidad, ¿sabes? Siempre tendremos que tener. Entonces, tendré que construir de cualquier manera
estas desvalorizaciones, ya sea delegando primero al agente si él resuelve, si él no consigue resolver, yo mando para el humano, o en caso de que el agente caiga, yo delegue para el humano, hay varias situaciones diferentes ahí. Entonces, al final, yo no veo que se construya algo, estamos construyendo dos cosas diferentes.
Están complementándose, cuando estaba hablando con Ronaldo, porque los nombres son exactamente iguales. Le pregunté si estaban haciendo documentos de comprobante de residencia. Y el mismo nombre que estaba en el componente de documentoscopia de comprobante de residencia, pero no, creo que las finalidades son diferentes aquí.
Y hay un poco que...
Ese sí es un punto que necesitamos analizar, es que la solución que tenemos envolviendo modernización, dónde van a habitar las tareas de informalización, eso cambia completamente, dónde colectar los datos y todo eso. Dónde van a colectar y almacenar esas informaciones, cambia completamente.
Es una tarea de grey zone. Una política debería tomar esa decisión. Y dado que la política no consiguió tomar esa decisión, tengo una derivación para un back office. No estoy haciendo distinción si es humano o si es un agente. Tengo que derivar una grey zone, una política, para una tarea de back office.
humano o cosas así. Entonces hay una gran mudanza aquí. ¿Dónde creo que tenemos sinergia de reaprovechamiento? Creo que es el miolo, el agente en sí, el agente especializado en validar el CNH y dar el output. Ese miobo debería ser agnóstico a la solución, debería no tener dependencia de dónde estoy consumiendo, debería tener un input y una salida. Estos pedacitos deberían tener bastante foco. Inclusive, aprovechando, diría que no daría tanto foco en la arquitectura.
como en soluciones, crear aplicaciones, como escalar, daría foco en hacer estos agentes funcionar porque después vamos a tener que pegarlos y replicar para otra estructura. Entonces, si construyo toda una estructura redonda, probablemente ella sí va a dejar de ser usada, o sea, estoy poniendo esfuerzo donde tal vez no necesite en este momento.
Perfecto, solo para darte el contexto Aurelio, tenemos un plazo muy agresivo en relación al tiempo que tenemos para... para tratar de tener un impacto real sobre el proceso de formalización de hoy. Entonces, algunas de las cosas que yo entiendo que realmente deberían ser agentes productizables en relación a, yo voy a recibir el input de un documento aquí, por ejemplo, CNH independiente de la B.U.
del proyecto, a nivel producto, en fin, y decir los datos determinados ahí. Visando eso, a gente até después, a gente até colocó aquí, en el caso, yo coloqué un ejemplo de un contrato que a gente definió de saída. Un contrato que definimos de salida para cada agente de ser una estructura fixa, por ejemplo un header fixo con el ID del agente, el nivel de confianza, el riesgo, etc.
el reasoning que tomó, algunas lags y una parte mutable de metadatos que van a ser informaciones genéricas específicas para cada agente de determinado contexto. Entonces, yo entiendo que aquí realmente, en este miolo, debería ser algo más productizable posible para ser reaprovechado en varias otras zonas.
Pero creo que también entiendes que cuando el plazo es más corto, a veces intentamos buscar algo que no sea tan... a veces puede ser más ideal en este caso. Pero yo concuerdo con usted que teníamos que mirar. Todo esto aquí son cosas que usted podría aprovechar, tanto en alto fin como en alto equity.
porque son cosas que acontecen en ambos lados, la análisis de la historia, etc.
No, sigue el juego de ustedes, porque en este momento ustedes están validando la idea, están validando el modelo, la interacción con la gente, la confiabilidad. O sea, lo que va a ser valioso para después de crear una solución escalable es cuál es el producto que usted va a usar, cuál es el workflow, cuáles son las métricas de validación.
no se atiende tanto a crear una solución tan robusta, eso es lo que apunto. Justamente porque a la hora de crear y escalar esto aquí para la solución, vamos a tener que rehacerlo. Entonces, sigue para hacer funcionar y validar los modelos y todo lo demás.
Una cosa es poner allí... La embalización es otra cosa, yo escalé eso para 100% del fluxo. Entonces, hasta ahí hay mucho chau. Este es el punto, ¿sí? Sigue tu trabajo, está bien alineado. A excepción del agente del CRIVO, todos los demás son exactamente iguales y tienen las mismas políticas de autoegos.
¿Cuál va a ser la diferencia y el desafío para nosotros de arquitectura? ¿Las tus MCPs van a ser diferentes? Porque los datos de Acreditas, ¿sabes cómo funcionan los plugins allí? Entonces, cambia, tipo, voy a tener que buscar ahora de otras fuentes, no necesariamente son las mismas.
Yo creo que un punto para hablar después, en el futuro, es lo que deberíamos, cuando el crivo funciona solamente como un data collector, y no como una política, en fin, yo no tomé una decisión sobre aquella política, versus el punto que yo debería, a veces,
usar la propia solución del proveedor directamente. Y también hay otro punto, que son estas fallas técnicas que se tienen de latencia. Ya hemos percibido que sucede algunas veces. Pero eso nos da la robustez para pensar en cómo hacer la solución. Pero en modelos de agentes, todos son replicables para AutoEpoch, ahora los tools van a tener que ser diferentes.
porque es como recibir los íntegros. Sí, pero ahí está, las pruebas son la solución final, ¿sabes? Sí, sí. Esa es la solución final, porque hoy el lugar en el que voy a hacer análisis de un documento de adreses, yo no voy a colectar un adreso para hacer análisis, es exactamente igual para consignado, exactamente igual para autoact y para homeact, o sea,
Yo voy a construir una solución única para todos los productos. Ahora aquí está la solución porque está en autofin, hay una solución diferente allí. Pero a medida que nos aproximamos de autofin también de la solución, también vamos tomando las soluciones aquí para poder mudar.
Y sobre el CRIV, el Data Collector, el CRIV debería estar utilizando sólo para las decisiones. Yo debería estar usando, mirando solo el único resultado allí. Que es, si fue aprobado o rejeitado, el prisionero. Yo no debería estar usando las otras informaciones allí, ¿no? Si yo necesitara hacer la colección de datos, yo debería estar usando el RDA.
es la que deberíamos estar usando, y en ese punto yo trocaría una idea con Edu, Edu está bien enfrente de ese punto de hacer que usemos el RDA como un punto central de colectividad y no el CRIVO, el CRIVO es solo para tomar decisiones. Perfecto, pero yo creo que culturalmente, Aurelio, todo se pone en la política del crimen. Y entonces las personas dicen, ah, no, hay que conectarse con el apoyo, por ejemplo.
Pero no va a haber ninguna decisión, solo repasar. Tanto que no sabemos si se falló Azapé o se falló Crivo en la hora de buque faltado. O si fue nuestra aplicación y se colocó en la camada intermediaria. No, porque tiene que ser el Crivo y el equipo de motores.
No, porque tiene que ser el equipo de fraude y tal. Así que creo que hay una cultura, ¿no crees? Creo que el CRIVO es un data collector y no el RDA, pero creo que eso es genial. Tal vez después de empezar a padronizar. con lo que tiene que ser en cada cosa, porque me parece que no está bien claro. Aún he hablado con Miriam sobre esto, pero creo que es genial que nos envolvamos, Edu, sobre este tipo de temas también.
no debería también, y así, allí en la nueva estrella de AutoEct, no usamos el cribrillo para colectar datos, lo usamos solamente para tomar las decisiones. No sé si Rolofo tiene algo más para comentar. Solo un último punto, solo para explicar en relación a lo que usted colocó de métricas. Hoy ya tenemos, al menos hasta el de Krivo, y estamos subiendo esta semana el 4 y el 5,
en producción, en este esquema de ShadowMode. Tenemos aquí, tomando en CRM Bridge, un paso antes, y nosotros ejecutando. Y aquí es interesante decir que toda la ejecución pasa por una camada nuestra. Entonces, los agentes son... proyectos en el Langflow. Nos ponen una API que vamos a consultar y pasamos por esta camada. Persistimos los resultados en una base de datos nuestra histórica de ejecución.
para que justamente tengamos en nuestro equipo a una persona responsable por Analytics junto a una persona responsable por la mesa de formalización para examinar justamente la curacia de cada gente en relación... a lo que la analista sénior diría, si es un transbordo, si es una aprobación, etcétera. Pero, en fin, en el final, todos estos adjuntos dan este output estructurado que te expliqué, y vamos a pasar este output a un agente decisivo, que, basado en los criterios expuestos por la analista de formalización y las análisis,
de los agentes especialistas, va a decir si fue negado, aprobado o, en fin, transbordó, ¿cierto?
Él abre el mapa, Google Maps, mira la geolocalización, para ver si se da, la foto, etc. Entonces es un proceso muy manual, ya que conseguimos... resolver buena parte de estos problemas, estamos ahora en esta parte de la inspección, hablando con un compañero de algunos puntos sólo. Pero es eso, creo que el desafío de este proyecto específico es como usted dijo,
Los agentes, y nosotros justamente disponemos de los MCPs que necesitan para tomar las decisiones. Y la parte de arquitectura, yo concuerdo con ti, que tiene que ser algo para hacer funcionar, pero al mismo tiempo no se puede ser tan simple a punto de no tener ningún control.
sobre reflux, cosas de ese tipo. Entonces, yo pensé justamente en dos tabelas principales, que va a ser una para persistir el estado general del lead en nuestra automación, y otra para ser histórica. para que tengamos ese control analítico de la ejecución de los agentes.
para colocar una idea, que yo ya veo, por ejemplo, que comencé a chimpear y quería una aplicación propia para hacer orquestar los ajuntos. Y aquí estamos usando el...
Hoy estamos utilizando N8n allí, pero la cuestión que te pregunté del temporal es porque en paralelo, sin afectar el plazo hasta que comencé con María, el low-code allí tiene varios problemas. en relación a cómo vamos a lidar con un workflow longo en relación a retentativas. Por ejemplo, si un agente específico falla en ese flujo, ¿cómo vamos a dispararlo de nuevo? ¿Cómo vamos a disparar todo el flujo?
Cada agente tiene un nivel de control de retentativas y cosas de ese tipo, pero yo entiendo, personalmente, que deberíamos tener una camada nuestra, que yo definí como orchestrator, que va a utilizar temporal junto con esta tabla de estados para orquestrar la llamada de los agentes de una forma determinística.
Así que yo pienso que tenemos que tener esa camada más, claro que eso lleva más tiempo. Así que hoy estamos utilizando un código bajo para que ya tengamos las políticas de producción y persistir en los resultados para que las chicas entiendan sobre los prompts.
Yo concuerdo que la forma en que lo comentaron no es la ideal.
porque el proveedor actual va y cambia la precificación, dobla y tenemos que correr. Y está acoplado a la red temporal. Y si fuéramos a una solución mirando para el temporal, sé que contrataron al temporal Cloud, pero él también es open source, podríamos ponerlo como self-provided en el último caso.
Si, en el ultimo caso podriamos colocar como alversar o alversar eso.
Muchas gracias.
Eso es todo, ¿verdad? Vale, Orelio. Gracias, chicos. Gracias, Orelio.

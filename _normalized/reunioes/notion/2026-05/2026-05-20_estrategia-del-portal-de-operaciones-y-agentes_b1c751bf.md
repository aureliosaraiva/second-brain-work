---
title: Estrategia del Portal de Operaciones y Agentes ‣
date: 2026-05-20
datetime_madrid: "2026-05-20 22:15"
datetime_brt: "2026-05-20 17:15"
source: notion-meeting-notes
notion_page_id: 366ed3be185b80d68640eff4b1c751bf
notion_url: "https://app.notion.com/p/366ed3be185b80d68640eff4b1c751bf"
series: Avulsa
type: Alinhamento
language: ES
topics: [Backoffice, IA & Agentes, Nova esteira]
people: []
has_summary: true
has_transcript: true
transcript_words: 5293
raw: _raw/reunioes/2026-05-20_estrategia-del-portal-de-operaciones-y-agentes/notion-b1c751bf.md
raw_id: reu-2026-05-20-estrategia-del-portal-de-operaciones-y-a
---

# Estrategia del Portal de Operaciones y Agentes ‣

## Resumo

### Visión y Estrategia del Portal de Operaciones
- El portal de operaciones se concibe como una solución transitoria con vida limitada, por lo que el objetivo es minimizar la complejidad y el esfuerzo dedicado 
- La estrategia se enfoca en maximizar la reutilización de lo desarrollado, pensando en un futuro donde las operaciones se monitoreen desde centros de control con visualización en pantallas grandes
- El modelo futuro contempla infraestructura crítica operada por toda la compañía, con agentes conversacionales atendiendo clientes y tareas de back office, todo visualizado en pantallas con alertas en diferentes niveles de criticidad
- El portal de operaciones como equipo dedicado tiene una vida predefinida - una vez construidas las interfaces iniciales, otros equipos como AI Factory desarrollarán sus propias interfaces de gestión
### Tres Momentos de Evolución
- **Momento 1** (actual): Intervención 100% humana en MDO y OGM para seguros
- **Momento 2** (en desarrollo): Foco en autoatendimiento del cliente en Auto Equity, Seguros y Home Equity, con el cliente pudiendo resolver su jornada sin actuación humana cuando no hay reflujos
- **Momento 3** (objetivo futuro): Combina autoatendimiento del cliente, agentes de IA manejando reflujos en una "grey zone", y solo en última instancia intervención humana
- En las próximas semanas habrá flujo dividido entre agente de IA y humano, con porcentajes que evolucionarán (2%-98%, luego 10%-90%, hasta 50%-50%)
- La nueva arquitectura contempla que 100% del flujo de atendimiento vaya primero al agente de IA y solo se delegue al humano cuando el agente no pueda resolver
### Funcionalidades del Portal
- El portal incluye dos páginas genéricas agnósticas al producto: visualización de DILAP y decisión asistida
- Las customizaciones y visualizaciones específicas por producto están siendo trabajadas por los equipos de Auto Equity y Seguros
- La visualización de propuesta es 100% lectura - ya está en producción desde hace 2-3 semanas
- La funcionalidad de decisión asistida incluye edición: aprobar, rechazar, pendenciar tareas como vistoria, comprobantes de residencia, etc.
- El portal permite ver tareas, histórico y registrar comentarios del analista
- Se eliminará el concepto de "línea del tiempo" en favor de un "histórico" centralizado
### Desarrollo con Herramientas de IA
- El prototipo de Auto Equity fue desarrollado con Claude - trabajo de 3 semanas completado en menos de 24 horas
- Se utilizó Cloud Design y Co-Work para los prototipos, siendo uno de los primeros casos de uso
- Existe el desafío de que Cloud Co-Work no puede leer exactamente los componentes del Design System en Figma, requiriendo ajustes manuales de tipografía y color
- Para herramientas internas de vida corta, la perfección en tipografía no es crítica dado que es refactoring de funcionalidad existente
### Harness de Desarrollo y Autonomía
- Se está trabajando en un harness de diseño que permitirá a los diseñadores no solo entregar HTML sino también conectar a las APIs del backend
- El objetivo es que personas sin conocimientos técnicos puedan construir pantallas directamente usando herramientas como Claude, sin necesitar Figma
- El proceso progresivo contempla 4 pasos: 1) automatización del ciclo de desarrollo para ingenieros, 2) incluir Product Owners y Designers en el proceso end-to-end, 3) permitir que analistas de BU creen especificaciones y artefactos en Figma, 4) permitir que cualquier persona cree prototipos
- El paso 1 se implementará en el próximo mes escalando a los 50 squads, y ya se comenzó a trabajar en el paso 2
- El portal de operaciones se considera una oportunidad perfecta para probar este modelo de desarrollo autónomo
### Automatización con Agentes de IA
- Los agentes de back office para vistoria y documentoscopía ya están prácticamente listos para AutoFin y Auto Equity, con tasa de acierto del 92%
- El uso del portal para consultores que hacen chequeo de vistoria no será necesario porque los agentes de back office ya resuelven esto
- La automatización incluirá validación de fotografía, comprobante de renta y residencia sin necesidad de analista humano
- Los agentes conversacionales de ventas todavía están en desarrollo y tomarán más tiempo porque la tasa de conversión aún no está al nivel esperado
- Las pantallas de decisión asistida estarán disponibles solo para el transbordo humano cuando los agentes no puedan resolver
### Gestión Organizacional y Cartelización
- El motor de distribución y cartelización no se construirá internamente - se delegará a Zorro CRM
- Zorro CRM tendrá la visualización real-time de todas las operaciones, carteras, filas y pendencias, tanto para ventas como para formalización
- La primera entrega nacerá sin cartelización, lo cual es polémico pero es la realidad de esta etapa
- La falta de cartelización es un bloqueante para aumentar el porcentaje de migración a la nueva plataforma
- El consultor verá las tareas de sus clientes según la jerarquía: consultor → Team Leader → coordinador
### Próximos Pasos y Dependencias
- [ ] Aurelio y equipo continuar discusiones con CJ Tools sobre Discovery para implementar cartelización
- [ ] <mention-user url="user://bf1347d6-aee0-4248-bec6-8ed66d51573c"/> tiene reunión mañana a las 9am con equipo de back office
- [ ] Tomar un día completo en el próximo sprint para alineación entre AI Factory Ventas, AI Factory Colecciones, AI Factory Back Office, Portal de Operaciones y Arquitectura Nueva para mapear dependencias
- [ ] AI Factory Back Office necesita coordinar mejor con modernización de arquitectura, colecciones y ventas para evitar trabajo que no será útil
- [ ] Continuar trabajo con diseñadora Carol en MCP de Figma para GitHub
- No se puede escalar la operación de la nueva organización mientras la plataforma no soporte todos los casos de uso
- El transbordo humano de vistoria será muy pequeño, pero el de ventas de Auto Equity todavía será un gran porcentaje hasta que mejoren los agentes conversacionales

## Transcrição

porque es algo transitorio, para una vida corta, cuanto menos esfuerzo, dedicarse al tiempo, los timers, mejor, es un objetivo, minimizar la complejidad. Segundo, cómo podemos maximizar la reutilización de lo que estamos desenvolviendo, los modelos del futuro que no es un portal de operaciones con un humano haciendo tareas, Imaginando el mundo de Science Fiction, sería la cara que está sentada en una tela, una tela así grandona, una nube de puntos ahí que se están
Es como el caballo que mencionaste anteriormente, el electrónico. El caballo robot.
El caballo robot que mencionaste anteriormente. Está viajando en la frente y...
¿En un centro de control? No, o en un data center. En un data center, pues... Tampoco, yo tampoco sé.
Como pedazo de telemarketing.
O que te vea eso, ¿eh? Esa es la metría. Esas personas que son costos, ¿no? Esa es la metría, exactamente. Primera, es como N1, N2, ¿no? Están oyendo 200 estrellas en paralelo, ¿no? Que para una persona externa es imposible entender lo que están oyendo porque tienen diferentes indicadores. Estás básicamente, visualmente monitoreando lo que acontece en diferentes estrellas, ¿no? Cuando hay un incidente grave, inclusive no solo visual, sino auditivo, una alarma o...
Están oyendo de repente que está aconteciendo un problema de caudal en una válvula central, entonces tienen que oír y tratar de resolver de forma, primero automática el sistema, segundo si no, o nivel 1, y si no, o nivel 2 de atendimiento, o si no ha escalado un incidente grave. Una forma de operar una infraestructura crítica, puede ser un tratacente, una cita eléctrica, yo visualizo eso exactamente igual.
Hay infraestructura crítica operada por toda la compañía, centros de agentes conversando con clientes, haciendo tareas de back office, etc. Todo eso está siendo visualizado en telas, no en pantallas, y de repente tiene alertamentos que son transbordados a un mano en diferentes niveles de criticidad.
¿Hay un N3 que está ya con un negocio en Pegay? ¿Cuál es el problema? Esta bien, pero no es eso. No, no, estamos parados. Estamos parados.
Está claro, entonces, para mostrar el futuro. Pero tengo un punto, así, que ya voy a traer un ponente. Traer un ponente. A gente tiene un slide que a gente va a entrar un poco más en detalle, pero esta visión de abrir la ventana y tener un monitoreo sería de los agentes de agua. Es el objetivo que yo hablé de maximizar la reutilización.
Cuando hacemos algo, pensar: esto que estamos haciendo va a poder ser aprovechado ¿Se puede hacer un portal futurista o no? Si va a poder ser reutilizado, podemos inclusive dedicar más tiempo a ese movimiento. Si no, la vida va a ser corta, vamos a minimizar los recursos.
Esa corrección de rota, el barco va siendo para allá y el sistema corre para allá, yo, la gente, ¿quién va a hacer? No, no hay una portada. Solo que dejarnos a la gente hacer las cosas y no tener a nadie nunca controlado y no podiendo controlar, y ahora probablemente no deseemos un futuro de la humanidad,
El portal de operaciones, en cuanto a un equipo dedicado, creo que tiene una vida predefinida allí.
Porque una vez que construimos las "fecinas" para tener esas interfaces, después, ya estaba hablando con el equipo de AI Factory, Cuando ellos comienzan a desarrollar las interfaces para gestionar sus agentes, ellas suceden dentro del portal de operaciones. Entonces, el equipo del portal de operaciones solo preparará ese primer camino, después vamos a otro lugar.
Lo importante es cuál es el tamaño del barco. Exacto. Entonces cortamos el barco. El barco, pues, no es cruzar continua. Yo gustaría tener las cosas. Sí, sí, sí.
Este slide ya lo vimos en el último monográfico, pero solo para pasar aquí. El momento 1 es donde estamos hoy. Aquí todavía hablamos de MDO, OGM para seguros y es una intervención que aún es 100% humana. El Momento 2 es lo que estamos trabajando. Tiene mucha conexión con todo el programa de modelización de arquitectura. Y este Momento 2 es el foco en el autoatendimiento del cliente. Hemos hablado mucho de autoservicio tanto en Auto Equity como en Seguros y luego en Home Equity también.
La idea es que el cliente pueda autoservirse en esta jornada. Si él puede autoservir, tiene una acción concluida, entonces no necesitamos una actuación humana porque él va a poder lidiar con refluxos dentro del autoservicio.
No es autoservir la palabra, es servir con un agente que no va a ser humano.
No, las dos cosas.
Aún no tenemos el evento siempre la primera vez Si es el señor perfecto, no hay que hacer. Tendrá concluido siendo humano, pero luego tendrá concluido con la gente de ella o deshacerse con un humano. En el momento 2 tenemos unas pocas semanas. En el momento 3 está a la otra esquina.
Ahí Ricardo, yo creo que eso que está comentando es lo que representamos en el momento 3, que es que todavía tenemos el autoatendimiento del cliente, la jornada por la que él va a pasar, El puede tener una jornada sin agente y sin humano, puede concluir solo, digamos así. Si cae en algún reflujo que no podemos lidiar con él dentro del autoatendimiento, tiene una grey zone. Yo tengo agentes que actuarán dentro de esa grey zone, entonces, podrán lidiar con ese reflujo.
Y, por último, Tenemos una decisión que puede ser jugada por una persona, por un humano.
Pero la realidad que vamos a tener en las próximas semanas va a ser que aquí va a haber flujo dividido en dos. Porque parte del flujo va directamente a la empresa, que es la que nos coge las ventas, y parte del flujo va directamente al transporte humano. Eso es lo que está sucediendo ahora mismo. Ahora tenemos 2% y 98%. Va cambiando 10%, 90%, 50%, 50% Eso es la solución actual de AutoECD.
Pero yo comencé con Ezequiel esta semana inclusive. Vamos a empezar a trabajar para poner a los agentes en la nueva arquitectura y la premisa es: 100% del flujo de atendimiento va para el agente de cara y solo vamos a delegar al humano cuando el agente bloquear o no se puede resolver.
En la nueva arquitectura.
Solo para explicar más o menos dónde está el momento.
La identificación sucede en las arquitecturas.
Entonces tal vez haya un intermediario que no está representado, que sería la arquitectura actual o la nueva. Esta es la realidad de los próximos meses. Sí, mañana la arquitectura actual, después de mañana la nueva. Entonces, queríamos representar, solo para tener un poco de visualización de las páginas del portal de operación. Estas dos páginas, tanto la de visualización de DILAP como la de decisión asistida, son genéricas, independientemente del producto, cuando la persona
Si acesamos, podrá ver estas dos pantallas. Es del portal "Agnóstico a Producto". Todos tendrán esta visualización. Y aquí ya empezamos a entrar en las especificidades de cada producto. Y aquí son customizaciones y visualizaciones que el equipo de Auto Equity trabajó y el equipo de seguros está trabajando. ¿Cuánto de esto es lectura vs escritorio? Esto es 100% lectura.
Esto es solo lectura, que es la visualización de la propuesta como un todo. No puedes editar nada. Esto ya está en producción desde hace 2 o 3 semanas. Hoy él puede leer.
Son tareas de formalización.
Acaba cayendo algo en la formalización. Cuando aprueban un alerit, ¿tienen una nueva señal o algo así?
¿Cómo estamos haciendo el desarrollo de esto?
Esto ya está listo. El equipo de seguridad y autoecto es el responsable por construir la base. Y los propios equipos de seguridad y autoecto se populan con las informaciones específicas.
- El Ricardo está atacando el tema de "Po, esto es turma, no es ingeniería que está haciendo esto en 2026". Eso da un poco la sensación, el olor que hablábamos antes de ser seguros.
- Todos los protótipos fueron hechos con pocos años. Todas esas telas que... - No, no fue el tiempo. - Desenvolvimiento. - Desenvolvimiento...
Espera, espera, vamos allá. La parte de Auto-Action fue desarrollada con Cloud. Ese fue el ejemplo que yo cité, Sergio. Yo hice mi trabajo de 3 semanas en menos de 24 horas. La parte de arriba, prácticamente hice casi todo en menos de 24 horas usando Cloud Code.
Fue yo, pero no es el patrón que estamos trabajando. Estábamos trabajando en esto aquí en la semana que lanzó Cloud Design y el co-work también, todo en la misma semana. Entonces, tomamos los protótipos, los montamos en Cloud Co-Work, creo que fue el primero en el Co-Work. Pero ¿cuál es el problema? Como estamos ajustando el Design Systems dentro de Figma, El Cloud Cowork no puede leer exactamente los componentes que tenemos en la creadita.
Pide un parecido y no acerta exactamente la tipografía, la color y todo más. Entonces todavía tuvimos que hacer un ajuste manual dentro de Figma para compor el Design System.
No, pero en este caso no es tan importante. Porque usted está...
No, aquí no tiene interno, eso es perfecto. Pero creo que todavía estamos... En este caso, es para el sábado, la flexibilidad de lo que queremos hacer.
Porque primero es refactoring, no es crear algo nuevo y luego tenemos que testarlo. Ya tenemos algo funcionando, queremos replicar de otra manera, es el caso típico de automatizar el código. Segundo, una herramienta interna, no una de cliente. O sea, la tipografía no es perfecta. Tercero, es algo que va a tener una vida de seis meses, nueve meses. Es el caso de que debería ser delegado o no tiene directamente la...
Este punto es altamente superado con la cuestión del design system, pero es un punto que no superamos aún con lo que estamos trabajando. ¿Cómo es que construimos el MCP en Figma para que hagamos un dof de código directo en GitHub? Por eso es que la tecnología todavía tiene que ponerse a mano. Pero vamos a resolver esta cuestión del Figma en MCP y nuestro concepto aquí será el designer directamente y va a entregar esto aquí.
No, pero creo que esto no debería ser un bloqueante, ¿sabes? Porque, por ejemplo, cuando hice todo el proceso allí, no teníamos todo el diseño de Figma. No lo teníamos. Existía una idea del proceso entero. Yo dije: "Quiero todos los datos del contrato, quiero todos los datos del pagamiento, quiero los datos XPTO, monta para mí aquí". Él construyó toda la pantalla usando lo que ya conocía de base. Está perfecto.
No es porque es una herramienta interna, no necesitas ser fiel a esa persona. Si está 5 milímetros a la izquierda, 5 milímetros a la derecha. Pero está hablando de Design System, eso yo entendí. Eso, pero es una herramienta interna. No, no, sí, yo entendí que era por todo Ricardo, eso entendí, lo que estoy hablando no es. Para que un designer consiga colocar un código en producción, a gente no consigue lo mismo, ¿no?
O no, estoy errado. No, pero el designer todavía va a necesitar de ingeniería en cualquier situación hoy, ¿no?
No, estamos atacando, estamos atacando, oye. No se caramba, ¿qué tal? Esto es un... ¿La herramienta de visualización? Sí. ¿La herramienta de visualización no es más que una "query" colocada en una tela? Sí. No, no está en la práctica. La pregunta es: ¿la composición de la tela? Acabó. No hay cualquier estagiario que consiga hacer la creación de una tela. Y el consumo de información que se tiene que entregar a ese cara para poder mostrar el resultado en la tela.
¿Esto está siendo entregado como?
Esto viene directamente de los componentes de plataformas.
¿APIs que tienen?
Venden APIs de personal.
La pregunta es, yo soy un consultor que no me gusta esta tela porque odio esta tela, es un chimen comercial que quiere hacer las cosas de un modo diferente. ¿Qué falta para eso?
¿Y los skills?
¿Tiene los skills dentro del proyecto que permitan eso? Pero hay dos cosas, estamos construyendo un harness en design y eso es algo que tenemos que discutir juntos que además de entregar el HTML también conectará a la API en el backend y esto es altamente discutible y aún necesitamos entender cómo vamos a hacer eso pero es un harness, de la misma manera que hay un harness con los archivos en ingeniería, tendremos que tener design también
para que el diseñador ejecute todos estos pasos.
Pero esto todavía está dentro del mundo de la tecnología, pero el consejo que estamos aceptando es el... Es el líder del equipo de operación, es el XPTO, quien no le gusta la pantalla y quiere resolverla. Entonces, él va a bater en la pantalla de persona y va a construir la pantalla de él por su propia. Sin Figma, él quiere construir lo que quiera. Es un caso extremo.
Para mí, el punto principal, no es tanto este caso concreto ya está hecho, es más, aprovechemos estas oportunidades para llevar al extremo un modelo. Porque en otros casos es más complejo porque... tenemos un interfaz directo con cliente externo, tenemos que tener mayor turismo con el diseño. Pero este tipo de casos que son herramientas internas, vida corta, etcétera, aprovechan, veamos en las comunas oportunidades de estar al extremo ese modelo de que cualquier persona pueda hacer el desenvolvimiento directamente sin un soporte de ingeniería para encontrar dónde están las limitaciones de esa capacidad.
- Y por eso es que existe una vida determinada y Cualquiera podría hacer eso que Sergio está contando. Entonces, estamos creando un ambiente alrededor para que esas esquinas se construyan.
Estamos creando ese harness, pero al mismo tiempo necesitamos encontrar esas primeras oportunidades de que esas personas no tengan casa en un solo jardín.
Yo creo que el portal de operación es una buena oportunidad.
El portal de operación es una buena oportunidad. Es un caso perfecto, es un caso perfecto.
Pero entiendo que estamos trabajando en esto, como ayer, hablando con la diseñadora Carol, con K, ella está trabajando exactamente en esto. Mientras no resolvamos la cuestión del MCP de Figma para GitHub, no podemos hacer esto.
No necesito Figma, es lo que digo. El personaje de operación no necesita Figma para construir su pantalla. ¿Pero quién es el personaje de operación? Cualquier persona, puede ser Renato. Vamos a coger a Renato aquí. Renato quiere construir una pantalla de datos del cliente. Yo paso por él y dice: "Renato, ¿está aquí la API de ProUrsel o está aquí la API de los vehículos?" "Entonces, vamos a hacer esto aquí" "No, no tengo, estoy explicando el escenario aquí" Renato va a Cloud y dice: "Ahora él me pasó esta API, construye una pantalla con estas datos para mí" "¿Para él necesita Figma?" "No, no necesita Figma, Cloud va a crear la pantalla para él del modo que quiera" "En este caso no lo va a necesitar" "En este caso sí que lo va a necesitar"
Sólo que ahí sucede que puedo tomar esta pantalla que hizo Renato y disponibilizarla en el portal de operaciones porque Renato quiere que su equipo use esta pantalla. O sea, está compartiendo algunas cosas que él hizo.
Pero Aurelio, la cuestión que quiero aprender es: ¿Qué falta para hacer esto?
No hemos parado para ver este escenario. No hemos visto este escenario en el que yo entregue una API a Renato y compro... Pero no hemos olvidado que el escenario habla de Zyrox.
Aurelio, vamos a pensar, yo y Aurelio. ¿Qué falta para nosotros conseguir hacer esto y poner una pantalla en producción?
Mucha cosa, no hemos parado para mirar esto. Ahí está, en ningún momento hemos visto la posibilidad de diseñar y crear una pantalla automáticamente aquí. Yo entiendo todo el escenario, solo estoy explicando que es así. No hemos parado para pensar en cómo hacer esto.
Pero necesitamos presentarles el "harnessing" de diseño que tiene una persona pensando justo en eso. No hacemos eso.
Disculpen, quiero que estén entendiendo el texto de ustedes, ... de todo el mundo. Puedes estar pensando en colocar una tela por si quieres colocar, pero yo estoy pensando en cómo hacer esa información que está en los aportes de datos, los renales, cómo usar una esterilla de él, etc. No es un caso de design porque design tiene que ser un gatekeeper porque design es algo visual. Cada uno puede usar un design de un tercero.
El entra y todo, el anestesia en un tercero, me aplica y me coloca aquí. Pero que es ese skill ahí, probablemente, de design.
Exacto. El punto es, o sea, colocar aquella academia de decoración que yo quiero hacer, yo no necesito, imaginen que así, yo no necesito colocar el cindidijal.
Yo lo hago separado en un ambiente mío. Yo coloco en producción, un microsite, que lo que él necesita es No, no sé.
No sé, no sé, es lo que estoy leyendo. No hemos parado para estudiar, para viabilizar este tipo de escenarios. Podemos hablar de diseño, conectar y así, pero no es suficiente.
Yo creo que es un proceso progresivo. En la cadena, en la cadena de comienzos tenemos a la serie, provocando las reuniones. Luego tenemos a Biu, que nos dice volver un producto, o que sea. El trabajo de B.U. es típicamente de personas de M.P. analistas que son las que aterrizan un poco las especificaciones de qué queremos hacer. Luego eso conecta con los product owners, los tipos de diseño, etc. Luego eso acaba en O.C.
Melo que está hablando con el antiguo. Luego C.U.A. de Destin, etc. que está en Product Sound. Es un poco la cadena Javín donde todo suelo completo. El primer paso que estamos haciendo es hacer automatización de toda esta parte. Esto que es propiamente el ciclo de desarrollo del software, lo que vamos a transformar completamente, lo que vamos a colocar la próxima semana, que es todos los developers van a empezar a escribir código que van a orquestar a agentes en la parte de development de este impuesto a producción, etc.
Así que paso uno. Si hacemos algún teamer haciendo eso, más queremos escalar a todos los squads, a 50 squads. Luego, segundo paso, vamos a incorporar esta otra parte que son parte de los squads. O Product Owner, o Designers, son parte de los squads. Vamos a incluir que ellos mismos puedan desenvolver todo el proceso en tu end. Que el diseñador que trabaje en una herramienta que él firma, pueda lanzar todo el proceso a ti, por esta producción.
Ese es el segundo paso que estamos parando ahora. El siguiente paso será: ¿Por qué precisamos, de la misma manera que el designer no necesita falar con el deber, o ver test, etcétera, más? ¿Por qué la analista de la MIU necesita falar con el designer? No, la analista de la MIU puede hacer una serie de especificaciones, puede incluso crear en Figma los artefactos y luego continuar con el proceso en tu web.
Entonces sería el paso tres. El paso cuatro es que Fabio mismo, tiene una idea, comienza el asa de un prototipo en este IJIN para testar. Un poco recorrido, ahora mismo estamos, esto lo hemos testado, está funcionando, queremos escalar a los 50 watts. Eso va a acontecer en el próximo mes. Mas, tenemos que comenzar, que ya hemos comenzado, un poco el concepto de hardware, tenemos un hardware de IJIN IJIN.
Ahora queremos hacer el harness de squad completo y luego queremos hacer el harness de anillo completo. Es un poco el proceso.
Lo que Aurelio dijo es que estamos trabajando bastante en el 1, evolucionando, comenzando a evolucionar en el 2 y no necesitamos ir al 3 o 4. Sí, es un poco lo mismo. Hemos llegado hacia adelante.
Hace un tiempo el punto estaba más en un tema de visualizar versus editar. Por eso me he pensado también en el comienzo. La visualización es "low risk" es "high risk" el harness que se coloca para un "low risk" normalmente es mucho más suave cuando se limita la visualización es como si ya estés entregando eso en QuickSight para QuickSight, herramienta externa y tu amigo que está ahí y demás, entonces, bueno, eso por ahí, más o menos, vamos para allá.
Toma, si es en 10 minutos, 15 minutos, yo sé que
¿Qué es lo que hablamos que el equipo está trabajando hoy? Aquí, Sergio, ya tenemos edición. Ya comenzamos a hablar de las decisiones asistidas.
Aprobar, rechazar, pendenciar. Es solo un ejemplo de vistoria, por ejemplo. Cualquier tipo de actividad de vistoria, de provas de residencia, puede ser. Y ese de aprobar, rechazar, puede tener subtarefas dentro. Y puede variar según el tipo de tarea.
y
Gracias. Gracias.
y así como de residencia y de comprobante de renda, de vestuario, hay varios tipos de tendencias que pueden aparecer para él, no solo de auto, sino de cualquier producto y que esté usando el portal de operaciones. Aquí damos un zoom dentro del portal de operaciones de Auto Equity. Aquí trajimos un protocolo animado para ver cómo está el portal de operaciones de Auto Equity. Si quieren dar un zoom. Ahí, Erika y Josh, no se preocupen.
- Creo que es importante destacar que nos dejamos bien alineados con los equipos de formalización de crédito comercial. La primera propuesta que hicimos con Claude, la conversación con los equipos fue basada en la primera versión que Claude hizo y fue de ahí que nos evolucionamos. Aquí está mostrando esta nueva visibilidad del analista, ver la tarea, la historia y poder poner el parecer de él, si va a aprobar, si va a negar.
y después de dar un doble check si él aprueba o no y ahí también puede comentar. Este es un ejemplo, ¿vale? Aquí están todas las tareas que tiene. Él llega, caracteriza y va a actuar en lo que tiene que ser hecho, en este caso, el comprobante de residencia. La misma cuestión. Y ahí a la derecha, que no tengo tiempo para ver la animación, tengo notas. Entonces, el analista también podrá dejar ese histórico de...
y los protótipos pasados con él, así que la idea es que aquí tengamos una actuación más simple y más fluida, pero que de alguna forma empiece negativamente en cualquier tipo de acción que tengan que tomar para conseguir concluir una operación.
Y es así, en la primera entrega está un poco parecido a lo que es, con muchas mejorías ya, entonces no va a existir más ese concepto de línea del tiempo, va a ser histórico, Evaluar la cuestión de las nuevas, centralizada para todo el mundo. Aquí en el texto hay algunos ejemplos de cosas que vamos a mejorar, pero hablando de visión del futuro, vamos a automatizar. Hoy, que es una analista de formalización validando la falta de auditoría, la idea es que no necesita que nadie valida, que esto sea automatizado y ya tenga un parecer si fue aprobado o no.
La misma cosa para la comprobación de rey y residencia. Y paralelo a eso, también tenemos un trabajo junto con un tipo de riesgo de... ¿Y la gestión?
¿Y finalmente se convierte en real-time?
No entiendo, repite. ¿Se convierte en real-time?
¿Se puede tener acceso a cuántas propuestas están aquí siendo actuadas? ¿Eso ya no acontece hoy, no? No. No me dio hora. No me dio, es real time. Claro. No me dio, es real time.
Sí, pero si usted puso una base allí.
O sea, entrar y dar los estrellas de la filtro. Todos los clientes que están en mi gatera. No, eso es sencillo.
Vamos direccionalmente para poder extraer eso muy fácilmente.
¿Cuál es una de las frustraciones clásicas? Tienes un consultor que tiene el control de la cartera, entonces él sabe cuántas están pendientes de aprobación. Por ejemplo, un líder de equipo que no sabe si tiene la cartera completa. Normalmente no tiene. Entonces, ¿qué tiene que hacer? Tiene que entrar dentro de cada uno de los consultores para ver lo que tiene. Hay relatos que se crean, que son puentes que se lanzan, que están separados por las operaciones.
Y hay un VP, un general, que dice: "Pues, ¿cómo está la fila?" Entonces, la fila tiene el Dump y la Base que se rodan al final del día, que están en D+1. Y el general dice: "Pues, ¿qué sería lo normal?" que yo entro con permiso, me agrega a todos los clientes, filtro operaciones, pide la aprobación, llega ahí, botan más de 50, así que un contador que aparece en las 143 operaciones. Es así de simple.
Eso está en Zorro CRM, porque es allí que va a haber la distribución de toda la cartelización, fila, pendencia... Para ventas también. ¿Para ventas? Para ventas también. Allí vas a tener la visualización real-time de todo lo que está sucediendo. Va a estar en Zorro. Eso. Y allí puedes crear un dashboard, lo que quieras allí.
No entiendo, ¿por qué aquí no vemos eso?
¿Por qué un hombre no siempre tiene lo que está por debajo? La visualización va a tener todas las tareas, entonces va a tener que ver si Renato entra.
Así que Renato no tiene tareas, es el tímido Renato que tiene tareas. El tímido Renato tiene tareas. La pregunta es: ¿por qué Renato no podría entrar con la super cuenta de él, que está en la jerarquía normal, y traerle todo lo que está por debajo? Es por la relación de cada uno, ¿entendió? No, no, es un partido que tenemos. ¿Qué es lo que yo quiero?
¿Cómo se gestiona cada persona, cada equipo, cada cartera, cada estatus, cada cosa? ¿Qué es lo que yo tengo aquí para hacer?
La gestión de esto va a estar en las oficinas. ¿Y la formalización?
Todo, todo. Para todo. Para el exterior. Para el exterior, sí. ¿Y el contenido no se tiene que entender?
Es que el motor de distribución y cartelización de este proceso, este motor no lo construimos internamente. Lo delegamos a las oficinas. Yo soy el consultor que entra dentro del portal. El consultor está gestionando la tarea.
Y su cartera. Yo soy el consultor que reporta para un Team Leader, que reporta para un coordinador, que reporta para Renato. Yo entro con el consultor, entro con el negocio. Allí tengo 10 clientes. Entonces, tengo las tareas de los 10 clientes. Se ve allí, enseña con los 10 clientes. Eso está claro, ¿no? Es así que funciona. y voy entrando por uno y voy resolviendo, etc.
Eso, pero tiene un paréntesis, vamos a nacer sin cartelización, y vamos a nacer sin cartelización, eso es polémico. Parece bastante polémico nacer sin cartelización. Y ahí se va a emitir un comentario.
Yo tengo 49. Está todo ótimo, pero no tengo cartel.
Bueno, va a entrar un segundo tiempo, vamos, vamos, vamos a animar, sale, sale. ¿Ves la primera entrega que le está hablando? Que es un percentual mínimo de list. es ¿Cuándo entra la caracterización? Entonces comenzamos las discusiones ahora con CJ Tools, Discovery. Entonces la idea es que deberíamos entrar en...
Pero eso es un bloque para aumentar el porcentaje de inmigración.
Sí, es esencial para que nos quedemos.
Pero entendí que estábamos cerrando este cronograma de rollout basado en la evolución del portal de operaciones. Que lo hicimos en el tiempo. Primero entra la formalización, luego entra la venta, los créditos y vamos abriendo la venta. El punto es, mientras no tengamos caracterización, no vamos a poder hacer nada.
A no ser que nos muden tan rápido.
Imagina el escenario que no queremos, nos mudan a que no va rápido. Pero es así, es una sopa.
No vamos a escalar la operación de la nueva organización mientras la estera no soporta todos los usos y casos Pero en el momento de las tarefas, estamos hablando de tarefas en la parte de formalización, ¿no?
De comentoscopio, de historia, etcétera. ¿Tenemos agentes de vendas o tenemos agentes de back office?
Para aquí, ¿entendemos qué?
¿No?
Yo veo a gente también de comercial, que a gente tiene formalización comercial y crédito.
No, porque estoy pensando, lo que es el caso del escalado de los agentes conversacionales de ventas, eso ahí va a tomar un tiempo. Ainda mejorando, la tasa de conversación no está al nivel que creemos. Va a tomar unos meses, va a ser más que nada. Más, la parte de los hallazgos de back office, de vistoria, documentoscopía, ya tenemos prácticamente listos para autofin y por tanto ya tenemos para autoequity.
Entonces, ese uso de portátil operacional para el consultor que está haciendo el chequeo de vistoria, no vamos a precisar de él. Porque ya está resuelto, los cuáles de Bacofis, estuve con ellos viendo, la tasa de Akurazi es 92%, ya, oye.
Yo tengo una conversación mañana, 9 horas de mañana con ellos, entonces no tuve la conversación con el personal de Bacofis. No, pero si está todo pronto, ya está. Yo no sé si están preparados para cuando empiecen a hablar de criaturas.
Entonces ahí la caracterización de la formalización está resolvida. El punto va a ser la caracterización de ventas que va a depender si el agente de ventas entra rápido o no. Es que el tema de la caracterización también...
Yo hago un concepto general, esa vida corta o por tal de operaciones va a ser principalmente para los consultores de ventas. Porque para la parte de back office va a ser tan corta que no va a ser.
No, pero estarían los 8% que no van a estar en la curación. No, la curación va a mejorar las próximas semanas.
Pero tú, ¿cuánto es el nivel de tareas que una caracterización? No es necesaria.
No es necesaria.
Pero solo para explicar, Ricardo. Esas pantallas están en esa última etapa, la decisión de asistir antes del agente. Eso. Eso. Esas pantallas están en ese punto. Entonces, cuando estemos con los agentes, Los agentes van a resolver y ni va a llegar a la pantalla.
-Eso.
-Ella ni va a estar disponible. -Esto es el transbordo humano.
-Eso es el transbordo humano. -Que es lo que está siendo hecho ahora. -El transbordo humano de la historia ya va a ser muy pequeño. -Sí, sí. -El transbordo humano de la venta de auto-equity, -ainda va a ser un gran porcentaje... -La catedral está aquí.
-La catedral está aquí.
-Tenía que hablar del que no tiene para vender. ¿Hay gente construyendo estos agentes de venta?
Sí, sí, el DEC ya está construido. El problema es el de atacar, es más complejo, no puede atacar más para sentirse.
Estaba conversando con María Moreira antes y salió una idea que tarde, en el próximo impreso, deberíamos tomar un día completo y estar en la misma sala. Ella es el factory de vendas, el factory de colecciones, el factory de back office. El portal de operaciones, arquitectura nueva, porque existen muchas dependencias que ustedes están gerenciando, conversando aquí y allá, pero probablemente no tenemos todas las dependencias bien gerenciadas y hacer cierta apuesta en común para identificar cuáles son los puntos que hay que resolver.
Pero eso es un plan y un plan de trabajo.
Sí, sí. No es un plan, es una presentación. Pero es identificar cuáles son esas dependencias y aún la gente no tenía bien mapeadas o bien resolvidas. Se va continuamente a... El centro de eso es AI Factory Back Office. AI Factory Back Office conecta con modernización de la arquitectura, con colecciones, con sales, con todo. Ellos necesitan coordinar muy bien o si no van a estar haciendo trabajo que no va a ser útil.
Sí, estamos hablando. Hay que explicar un ánimo más general Gracias.
no

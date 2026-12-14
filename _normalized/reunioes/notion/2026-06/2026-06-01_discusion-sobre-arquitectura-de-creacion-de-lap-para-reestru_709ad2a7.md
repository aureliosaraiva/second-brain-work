---
title: Discusión sobre Arquitectura de Creación de LAP para Reestructuración ‣
date: 2026-06-01
datetime_madrid: "2026-06-01 18:34"
datetime_brt: "2026-06-01 13:34"
source: notion-meeting-notes
notion_page_id: 372ed3be185b809f9f10f47f709ad2a7
notion_url: "https://app.notion.com/p/372ed3be185b809f9f10f47f709ad2a7"
series: Avulsa
type: Discovery técnico
language: ES
topics: [Arquitetura, Top-up & CCB-Mãe, Nova esteira, AutoEquity]
people: []
has_summary: true
has_transcript: true
transcript_words: 4915
raw: _raw/reunioes/2026-06-01_discusion-sobre-arquitectura-de-creacion-de-lap-para-reestru/notion-709ad2a7.md
raw_id: reu-2026-06-01-discusion-sobre-arquitectura-de-creacion
---

# Discusión sobre Arquitectura de Creación de LAP para Reestructuración ‣

## Resumo

### Contexto Actual y Arquitectura
- El flujo actual pasa por uniform, acquisitions, reglas y política, con una aplicación de AutoActive que direcciona a la arquitectura nueva o vieja
- En la nueva arquitectura, el flujo pasa por web y AutoIP Loans es responsable de crear la aplicación (LAP)
- Para reestructuración, cuando hay un pre-análisis cumplido en campaña de RDA, aparece un card en el app con el componente RDA integrado
- El equipo consultó si podrían usar la misma estructura que existe hoy en Uniweb, pero pasando una ID de campaña en lugar de requisito en línea
### Problema Principal: ¿Dónde Crear la LAP?
- El componente Solo solo entra en juego cuando ya existe la LAP
- Para reestructuración, solo se descubre el tipo de operación cuando el cliente entra en la experiencia y selecciona opciones
- Ya se conoce desde el inicio que es una reestructuración, pero no se sabe el tipo específico (aditivo, financiamiento, cambio de fecha de vencimiento, etc.) hasta que el cliente selecciona en la pantalla
- Una vez que el cliente selecciona, se debe actualizar la LAP con la operación correcta y las nuevas condiciones
### Opciones Discutidas
**Opción 1: Proposal Component**
- Una sugerencia fue usar el componente de Proposal para crear la aplicación
- Edu argumentó que Proposal depende de una LAP existente pero no debería saber cómo crear una
- Proposal es como un componente de biometría - puede estar en cualquier lugar de la esfera y no debería tener esa responsabilidad
- Proposal solo debería recibir la LAP como dependencia
**Opción 2: Componentes de BU (AutoActive Loans)**
- Colocar la lógica en componentes de BU tiene la desventaja de no ser reutilizable
- Si se implementa en AutoActive Loans, no será fácil reutilizar para reestructuración de consignado u otros productos
- Hay preocupación de que cada producto implemente su propia versión, creando códigos totalmente diferentes como sucede hoy con Auto y Home
**Opción 3: Lua Application**
- Edu sugirió traer más responsabilidad a Lua Application, dejando de ser simplemente pasiva
- Se podría crear un endpoint que permita crear una aplicación basada en ID de acquisition o ID de campaña
- Esto permitiría que equipos de BP usen N8n con solo una idea de lead o campaña sin preocuparse por los parámetros
- Marcelo diseñó esta idea de recibir un ID y usar las plataformas para obtener datos y crear LAP
- Esta responsabilidad es prácticamente lo que hace AutoReclose actualmente: pasa acquisition, obtiene datos de empresa/activo, y crea LAP
**Opción 4: Nueva Capa de Sugerencia/BFF**
- Se discutió añadir una capa adicional antes de Lua Application o un BFF para hacer la transformación de datos
- Esta capa podría abstraer si hay campañas, requisitions u otros datos para crear la app
- El problema es que cada nuevo canal (WhatsApp, web, etc.) tendría que replicar esta regla
### Consideraciones Importantes sobre Reestructuración
- La reestructuración NO siempre requiere una campaña
- Un cliente puede entrar directamente a la app y solicitar cambio de fecha de vencimiento, pular una parcela, etc., sin que haya rodado una campaña
- Es importante no depender de una campaña como premisa
- La "campaña" realmente es una nueva estructura de pre-aprobación más abstracta, usable para otros escenarios como límites de tarjeta de crédito
### Diferencias entre First Loan y Reestructuración
- First Loan obligatoriamente debe pasar por Acquisition mientras se usa la esfera antigua
- La esfera antigua tiene una repesca que detecta si hay contrato activo y lo convierte en top-up
- La esfera nueva es determinística: o es First Loan o es Top-up desde la creación
- Existe una "zona cinzenta" entre acquisition y LAP donde se necesita determinar si es repetición, si tiene contrato activo, etc.
### Restricciones y Timing
- El objetivo es tener la esfera de top-up en la nueva arquitectura hasta el fin del mes
- El equipo reconoce que probablemente esta no será una solución definitiva
- Hay mucha incerteza sobre el futuro de Acquisition y cómo debería evolucionar
- Acquisition hoy no conoce el contexto de referenciar un contrato PAI, ACCB MAM, o campañas de pre-aprobación
### Preocupaciones de Performance y Arquitectura
- Hay preocupación sobre el performance de Lua Application, que ya es usada intensamente por todas las BUs
- Ya existen algunas cuestiones para mejorar upgrade de infra
- Se está creando un nuevo entry point en Lua Application que hoy no existe
- Si se coloca en un componente de plataforma tan importante, hay riesgo si no se sabe si va a continuar
### Decisión Final y Próximos Pasos
**Consenso alcanzado:**
- Se decidió crear la funcionalidad en Lua Application
- La lógica se organizará en un paquete separado para mantener el código organizado
- Se reconoce que eventualmente Auto Active Loans también se moverá a Lua Application, junto con consignado
- El código debe estar en un punto único y centralizado
- Top-up y reestructuración aplican para varios productos, entonces algo ya está padronizado
**Implementación:**
- Se estructurará de forma separada, con una barrera para no confundir con los paquetes del V1
- La primera versión será solo un endpoint simple para crear una LAP genérica con producto, operación y datos simples
- Se usará SQS separado e infraestructura separada, todo dentro de un paquete que puede moverse después si es necesario
### Acción Items
- [ ] Aurelio Saraiva crear endpoint en Lua Application para creación de LAP
- [ ] Estructurar documentación sobre la implementación para debatir
- [ ] Crear discusión con Batero y Martelli sobre la implementación
- [ ] Documentar los tipos de operación y nomenclatura correcta en Lua Application
- [ ] Divulgar la nomenclatura correcta en ProductTechnology y fórums
### Cuestión de Nomenclatura
- Hay confusión entre términos del negocio (top-up, quitados, volta conmigo) y términos técnicos (reestructuración, repetition)
- El negocio cambia los nombres frecuentemente cuando cambia el liderazgo
- Se acordó que al menos TEC debe usar el mismo lenguaje internamente
- La operación correcta es "reestructuración" con "aditivo" como un tipo de reestructuración

## Transcrição

Y ahí, galera, vamos a iniciar, que acho que está fuera, está aquí.
Ahí, sólo para contextualizar, voy a compartir aquí un...
¡Adiós!
Es el punto de indefinición de la gente aquí. Hoy en First Law, tenemos un escenario que viene del uniforme, que pasa por acquisitions, pasa por algunas reglas, hasta política pasa. Y hay esta aplicación de AutoActive que de facto direcciona para la nueva arquitectura o no. Aquí hay una bifurcación.
O él va a la vieja jornada, o él va a la nueva jornada. Pero enfocándose en la nueva jornada, él pasa por la web, el curso de hoy en la web. Y aquí en AutoIP Loans es que tiene la responsabilidad de crear la application por final, que es el punto que estamos tratando de encajar.
Con reestructuración, la idea es venir a través del web. Desde el momento en que hay una preanálisis que está cumplida en la campaña del RDA, va a aparecer un card aquí en el app y ahí la idea es que este... este aquí está en el componente solo, el RDA está aquí adentro.
vamos al costumbre de Uniweb. Y entonces nos metimos en esto, porque fui a preguntar a los chicos, a Renato y a Marcelinho, si podríamos usar la misma estructura. que hay hoy, la diferencia es que aquí pasan un requisito en línea, nosotros no tenemos requisito en línea en este caso, pero pasaría una guía de campaña y aquí tendría la responsabilidad de juntar las puntas, ir al RDA, pegar cuál es el objetivo contratativo.
Y en Lourdes, a mí me sirve para pegar con la persona, con la garantía y crear lápiz. Y ahí fue que comenzó a crear... la discusión y los puntos en los que podríamos poner esa inteligencia que quería hablar.
y ahí yo acho que los puntos fueron aquellos que me levantaron en la treta.
el solo entra en jugada cuando ya existe la lápida
Exacto
Es que, para mí, Touchify es donde quien está creando el lápiz. Podemos centralizar, podemos hacer lo que quisiéramos, pero Touchify es donde quien está creando el lápiz. El lápiz solo necesita existir con un I.G., un básico de algunas informaciones, por un orquestador definido para donde va y pasa.
Y ahí yo entiendo que en el caso de reestructuración yo solo voy a descubrir el tipo de operación en el momento en que el cliente entra en la experiencia. Entonces, esa fue la discusión que yo tenía con el personal de Superportal. Como lo definimos en la lápida, incluso en Microsoft StoreKit,
Hoy tenemos tres atributos, que son el producto, la definición del producto, la operación y la operación y la restauración. Esto ya lo sabemos, incluso desde ese punto ya lo sabemos, la restauración. No sabemos el tipo de registración, si es aditivo o si es financiamiento, que es el objetivo, ese es el punto.
porque realmente quien va a decidir el tipo de operación, va a ser el propio, en el caso del tipo de operación. el mismo cliente en el momento en que está seleccionando. Hoy solo tiene el top up, pero puede elegir una parcela, puede elegir cambiar la fecha de vencimiento, puede hacer un top up de otra cosa. Tiene otras opciones.
Entonces, yo solo voy a saber en el momento en que estoy pasando por la tela. Cuando el cliente ya está en la tela, la lápiz ya existe y ya está dentro del orquestador. Y una vez que el cliente selecciona, yo debería actualizar la lápiz como la operación correcta.
Además del precio, aquí están las condiciones nuevas que usted seleccionó. Y el tipo de operación es, no sé, alteración de rendimiento con aditivo. chuteé alguna cosa aquí, entonces debería estar ahí, ¿verdad? Entonces, ahora el punto es... por eso es que así, tanto es fácil, ¿quién va a crear lápiz? Podría crear una lápiz rechutación, ahí es el ejemplo que le doy a usted, ¿vale? Podría estar en autoectilón, podría estar en autoectilón, pero el flujo debería funcionar.
independientemente de si estoy en un autoregistrador o no, podría tener un equipo de BP que tomó una planilla aleatoria, resolvió hacer un test, usó N8n con una planilla Google Sheets y creó varias propuestas en un tiempo que va a generar una APD, va a estartar un montón de procesos y yo podría enviar esto al cliente y hacer lo que yo quiera.
Debería funcionar así, debería diferente de la realidad, hay que pensar en lo que es posible. Por eso creo que la creación de la LAPE... Para mí debería ser tranquilo, ¿no? ¡Habla, Edo! Bueno, una de las sugestiones que la gente trajo fue usar el componente de propósito para ser el responsable de crear la aplicación.
Y así, yo creo que tal vez esta idea es porque estamos muy enviesados que Proposal sea el primer componente de la esfera o porque la esfera siempre comienza generando y mostrando una propuesta. Para mí el propósito depende de una nueva aplicación, pero no debería saber crear una nueva aplicación. Para mí el propósito es igual a un componente de biometría.
mañana puede haber una esfera en la que la biometría comienza con la biometría y luego el propósito y para mí sería la misma cosa, hablar de quien crea la aplicación, la biometría o el propósito Para mí, en ambos casos, son componentes que dependen de eso, que pueden estar en cualquier lugar de la esfera, y que no deberían tener eso, o podríamos replicar este comportamiento de crear un montón de lugares. ¿Va a ser en propósito? ¿Va a ser en biometría?
¿Va a ser en contrato? No sé, en cualquier lugar. Entonces, yo no pondría en estos componentes que son ajustables en los lugares de la espera. Yo creo que hay dos opciones. O dejar en estos componentes de B.U. que ahí hay una desventaja que no es reaprovechable. Entonces, si lo pones en este componente de alto...
Mañana, si quisiéramos hacer una reestructuración de consignado, de home, tendremos que implementar esta parte de nuevo. O yo exploraría la idea de traer más responsabilidad para la aplicación. y ella dejar de ser simplemente pasiva del tipo recibo los datos y creo entonces no tengo ninguna inteligencia sobre eso y no sé ¿hay algún otro endpoint que usted diga así, la aplicación quiere crear un registro nuevo?
basado en un ID de adquisición, basado en un ID de campaña, y tú te conviertes. Yo creo que se podría hacer esto sin tener reglas de BU, porque una vez que tengas un ID de campaña, tendrías una estructura genérica, que es cuál es el ID del control. relacionado y a partir de eso se tiene una persona y se tiene una garantía y se puede sólo replicar eso, o hasta el caso de Acquisition también, es una cosa más reducida.
Tal vez todavía hay algo que se necesita ajustar, un parámetro u otro, pero yo creo que es mejor. No sería malo tener la opción de que el propio Luapplication lo haga, porque si mañana el equipo de BP quiere crear una Luapplication y ellos están usando N8n y solo tienen una idea de líder o de campaña,
tendrán que tener esa preocupación de cómo crear una nueva aplicación, cuáles son los parámetros que tengo que reemplazar, ¿a dónde pongo el dato? Pero eso es todo. Yo concuerdo con la idea de que es bueno pensar en poner esta implementación donde pueda ser reaprovechada.
para no duplicar tanto, pero no me gusta mucho la abordación del propósito, porque, como dije, para mí él es solo otro componente en la cadera, no debería tener esa responsabilidad más. Para él es solo una dependencia que tiene que recibir.
Esta parte del propósito, en realidad, yo había imaginado que al principio había entendido de otra forma, que el propósito era parte de una visión un poco más amplia de reconocer qué es esta operación y hacer esta fuente para alinear la propuesta. Entonces, él acciona el componente para identificar qué era, si es una reestructuración, una repetición, qué era exactamente.
Porque hay algunos casos en los que se puede llegar allí y decir, mira, quiero crear una nueva originación. Y entonces, ¿será que realmente es una nueva originación? ¿Esto aquí no es un top-up si ya tiene un contrato activo? O vamos a resolver este tipo de cosas solo con la puerta de entrada de Aquilonia, no sé, de aquella...
ese flujo que nosotros diseñamos, ¿sabes? Me quedé más en duda sobre eso, por eso había hablado del propósito. Pero yo creo que el problema que vamos a tener, así, colocando también... en el producto es que yo entiendo que quien va a hacer ese link, por ejemplo, sale del RDA, quien que va a hacer esa llamada para Autoectivir?
¿AutoFx tiene que ir atrás y saber qué crear? ¿Esa sería la propuesta? Es como recibir un ID y usarlo en las plataformas para obtener datos para crear LAP. Creo que es lo que Marcelo diseñó. La idea de Edu también es buena, porque si está en el mapa, también está en la nueva aplicación.
Esa responsabilidad es prácticamente lo que está haciendo Autoreclose. Pasa la acquisición allí, obtiene los datos de la empresa, un ácido, lo crea y crea lápiz. Con eso ya se sabe bien que es First Law de Acquisition Edition. Y cuando viene en campaña, la idea es que él ya sabe que es una reestructuración. ¿Cuál es el tipo de reestructuración? Aún no lo sabemos. Pero, basado en la campaña, tenemos un adito contratativo, con el adito contratativo tenemos precios, tenemos garantías.
Estaría, digamos, agnóstico a producto, ¿no? Si a gente consiguiese, de hecho, hacer alguna cosa que sirviese tanto para home, cuando entrase, y para ir por los otros productos, a ver si pudo hacer una... una restauración, pero es algo a se levantar también.
Ahora sí, tendrá que ser antes de los pasos, en mi opinión, porque si no, tendremos que propagar esta dinámica de crear lápiz en todos los pasos.
Yo creo que en la Lua Application añadiríamos una camada que hoy no sé si hace sentido tenerla, porque ella ya expone un endpoint para hacer eso. Quien quiera usar... que utilice de una forma más coherente. Tal vez, tener otra aplicación para hacer esa responsabilidad, y esa otra aplicación es la que está viniendo del app. Es ese link.
No sé si usa Product API o un nuevo back-end para hacer esta transformación de dados. Un BFF para hacer esta transformación de dados y sólo crear LAP, ¿sabe? ¿Nosotros no podemos abstrair, solo con...?
Hoy hay un BFF en el medio, ¿no? del nuevo flujo. Sí, se puede hacer, pero cuando mañana tenga la creación de Whatsapp tendrá que hacerlo de nuevo. Y cuando lo haga en el flujo web tendrá que aplicarlo de nuevo. Pero siempre que haya un nuevo canal tendremos que replicar esta regla.
Pero también me gusta la idea de centralizar en la aplicación una caja de sugerencia. Porque estamos hablando de sugerencia, es eso que estamos hablando. Porque en Acquisition, si yo quiero limpiar la parte de Acquisition, voy a tener que usar un conjunto de datos.
Si yo creo a partir de la idea de la campaña, es otro conjunto utilitario. Si yo creo a partir de home, es otro conjunto utilitario. O sea, son operaciones de creación que no son, de cierta forma, reutilizables. Son muy específicas para ese contexto. Pero podría quedarse allí. Si este negocio crecer, podemos... o surgir algún otro lugar en el futuro, que sea mejor.
tal vez podamos centralizar, tal vez podamos redefinir Acquisition en el futuro y Acquisition sea un buen punto de entrada para todo esto. Pero yo solo no colocaría Acquisition ahora porque particularmente no sé cuál es el futuro de Acquisition. Pero yo pondría allí un encanto de sugerencia de una aplicación solo para crear esas operaciones allí, ¿sí? Vamos a mantener esto centralizado.
Sólo un punto de Marcelo, es que yo creo que esta reestructuración, hoy hablamos mucho de una campaña porque rodó un RDA, un proceso y disponibilizó estas informaciones. Pero la verdad es que la reestructuración yo podría iniciar mismo si no estuviese rodando eso.
O sea, no necesito una campaña, ¿verdad? Y la renegociación, ¿verdad? ¿Sí? Pero sería la renegociación, ¿verdad? No, independientemente. Puedo ingresar a mi aplicación y quiero cambiar la fecha de vencimiento. La fecha de vencimiento es una restructuración.
Yo no necesito una campaña, rodar una campaña para poder entrar en un aplicativo para pedir la alteración de los activos, ¿sabes? Entonces, sí, hay muchas cosas que podría hacer, pular una parcela, ¿sabes? Que están dentro del escopo de registración que...
Yo voy a empezar un flujo que no necesariamente es una campaña. Así que creo que es importante tenerlo en mente, que no todo en restauración es una campaña. Por eso comenté que es así. Para mí, lo que importa es quién está creando la lápiz. En el momento en que el cliente está presionando el botón de crear una nueva data de crecimiento, porque yo le doy una opción, yo podría coger su asset, su parcel y crear una lápiz automáticamente para adelante.
Es importante tener eso en mente, para no depender de una campaña, no hay eso como premisa. No, buena, buena. Esa escasez camada de sujetos que has dicho. Tal vez podría ser más abstrato, saber entender si hay campañas, si hay requisitos, si hay algunos datos para crear un app independiente.
Yo creo que si creamos un endpoint para eso, tranquilo, tal vez haya un endpoint basado en la campaña, basado en los varios manuales. Daría para crear varios endpoints con un use case diferente de creación. Siempre hay que recordar que la restauración no es solo la campaña. No, bueno.
El punto que me queda en duda es, ¿no puede haber una campaña para First Dawn?
una campaña que acaba direccionando y generando porcelana, porque me preocupo, porque hoy, mirando la tela antigua, todo entra para que exista. Eso facilita un poco para nosotros, porque todo pasa por ahí, hay los identificadores, todo bien. Ahora, en la tela nueva, tanto hace, porque ya estamos creando la lápiz temprano.
y rodamos todo sobre una aplicación. Pero, mirando de forma agnóstica, ¿no debería ser totalmente independiente del canal? Yo creo que es una buena cuestión de Alap, por ejemplo, porque es un sistema de plataforma y se va a aprovechar en varios puntos. Y eso va a disminuir, inclusive, la complejidad en la hora de golpearlo.
La aplicación que está llamando no necesita saber los detalles de Acquisition, ni de la campaña.
Otra aportación que veo que sería posible es invertir esto, hacer un workflow, por ejemplo, de un producto en la aplicación más vacía de SQL, donde tenemos una etapa inicial de reconocimiento y algún componente entra allí como primer paso para reconocer qué es esa...
Esta operación.
más esta etapa de crear una nueva aplicación vacía y crear este tipo de reconocimiento allí. Yo creo que podemos aumentar más la complejidad en un escenario de mucha incerteza que tenemos. Hoy en día tenemos algunos puntos claros que existen, pueden venir en vía móvil o en vía campaña, o pueden venir, por ejemplo, en caso consignado, vía CTPS.
Y yo mantendría ese escenario implicante, a medida que vamos evolucionando, vamos ganando maduridad para entender lo que es común, lo que es posible ser... Porque tal vez dentro de aquel punto que yo comenté antes, tal vez el acquisition sea esa puerta de entrada.
El problema es que yo no puedo definir cuál es el futuro que existe hoy. Necesitamos remodelar y entender hasta dónde va lo que existe y hasta dónde no va. Porque yo podría ya... los mismos procesos que Marcelo comentó de crear la campaña, la campaña podría crear lo que existe.
crear un acquisition, tipo Standby, que yo estoy reaccionando y solo quiero otra parte de acquisition. Podría, sería una opción, pero creo que él tiene mucha incerteza sobre eso.
Estamos llamando a la campaña, pero la verdad es que es una nueva estructura de pre-aprobación. La idea de la campaña es que sea un poco más abstrata para usar para otros escenarios, como por ejemplo, para lidiar con los límites de cartón de crédito, no necesariamente sólo con la pre-aprobación, pero sería el paralelo hoy a la pre-aprobación de Topap, que ya analizamos anteriormente.
solo va a dar opción para hacerlo o no, si se ha hecho esta análisis, si no, no hay otra forma. Y yo también pienso así, daría para todo pasar por Acquisition, el problema es que... Tendríamos que evolucionar aquisition, discutir aquisition. Hoy aquisition no conoce ese contexto de referenciar un contrato PAI, de qué es un ACCB MAM,
o campaña de pre-aprobación y cosas así, y se recibe pronto. Porque nosotros vamos a crear un Lead In Acquisition también, solo para que quede ahí el tracking de la parte de marketing y cosas así. Pero lo que nos preocupa mucho es el timing de esto. Tenemos un objetivo de, hasta el fin de este mes, conseguir tener esta cistera de top up en la nueva arquitectura.
Entonces, creo que es eso, creo que tal vez en este momento un medio térmico entre una solución que... puede ser extensible y rápido de hacer, pero creo que todo el mundo tiene que tener en mente que es muy probable que esta solución de ahora no sea definitiva.
Definitivamente necesitamos estudiar más y traer lo que existe. Así que eso, es una solución temporaria. Tal vez solo debamos pensar. Claro, creo que hasta los puntos de ser reaprovechable trae un poco menos de peso, pero no sé. No sabemos si luego o en el mes que viene alguien ya va a querer implementar algún otro flujo. Yo tengo esta preocupación.
la inteligencia de crear la entidad está muy atrelada a un flujo, a un canal específico. Entonces, creo que es eso. Tenemos que encontrar un medio térmico ahora, dado el escenario que tenemos.
¡Gracias! ¡Gracias! Estoy en pánico, no puedo soltarme.
Sí, solo necesitamos recordar que mientras estamos haciendo este rollout en la nueva esfera, usamos el requisito de IDE necesario para la primera originación. Si no, no rodamos ni APQ. porque estamos usando la pequeña estrella antigua. Así que solo hay que recordar que hoy tenemos esta limitación que obligatoriamente, para crear un Forstilón, tenemos que pasar por Acquisition.
Mientras no migramos ese flujo de lo antiguo, no lo conseguimos.
Yo no me mudaría a la alimentación en este momento, yo funcionaría sólo ahora para el tipo de gesticulación que ellos van a crear allá adentro. ese proceso allí, y así, cuando a gente tiver tiempo, a gente mueve de un autoact long para allá me echaré para después, no me echaré en el que está actualmente
Me pregunto cómo vamos a tratar para reconocer cuándo es una repetición y no un forcillón. Tenemos dos caminos distintos, uno tiene que entrar obligatoriamente por Acquisition y el otro puede crear directo. Así que es solo para que tengamos cuidado con eso. Ahora no estamos hablando mucho de top-up, ¿no? Y dentro de la esfera, porque tenemos un problema actual en la esfera, en la antigua esfera, que es, el lead que cayó ahí no tiene una pantalla diciendo, mira, ya tienes una...
Él va a hacer un nuevo pedido y no nos dice que sea un empréstimo con nosotros activo. No lo dice, crea como si fuera su primera origen. Ahí adentro hay una repesca que sucede. Entonces, miremos, sucede... una análisis, ¿hay algo activo? Sí. Ah, yo te nombré Topatio, por ejemplo. Y ahí empieza a segmentar por dentro. En la estrella nueva no lo tenemos, es determinístico en la hora de la creación.
o eléctrico por silón o autopapo. Estamos siguiendo este modelo. Creo que solo hay que tener cuidado aquí, porque no podemos transitar uno con el otro.
lo que sea. Ahora tengo una propuesta, una LAP, y necesito ejecutarla. Antes de la LAP, tengo un escenario que es el acquisitivo. Acquisitivo, aquí hablo de un acquisitivo en general. Y tengo un momento que es LAP. Aquí está lidiando con LAP. en el momento en que necesito crear un lápiz y luego lo ejecuto en Jet. Pero existe un momento de acquisición porque aún no tenemos certeza del futuro. Necesitamos rediseñar, remodelar. Y existe una zona cinzenta, justo en el camino aquí, que es acquisición, pero aún necesitamos saber si la persona es repetición, si ya tiene el portrato activo, si no lo tiene, si fue infectado, que es un poco el hecho de crear lápiz.
¿Sabes por qué me he dicho todo esto? Porque tenemos que tener cuidado, porque ahora tenemos muchas cosas al mismo tiempo. Tenemos la estera antigua. Topap no va a la estera nueva, porque tenemos esa regla. El único modo de entrar en Topap es por este otro, pero aún así puedo ir a la Estrela Antigua y hacer como si fuera un forstilón. Él va a reconocer Topap, va a dar palo y va a romper en la Estrela Antigua.
Así que creo que esta cuestión está un poco caótica, este tema antiguo, nuevo, Fursilón y Papi. Vamos a tomar cuidado con eso para... Sí, vale, solo hay que olvidar este desuso que hicieron. Eso.
Bueno, lo noté aquí, AutoActive Loans versus Low Application. La LAP, no sé si podemos tener algún problema de performance. Hoy está siendo usada bravamente por todas las BUs, y estamos adicionando una nueva capacidad a ella. No sé si a corto plazo podríamos analizar esto para ver si necesitamos un refacto. Hoy en día no sufrimos, pero ya tenemos algunas cuestiones para pujar de upgrade, de infra.
Y mi preocupación es más esta, si vamos a la aplicación Lua, por ser una aplicación un poco más que solamente una originación. Pero iría de todos modos, independiente. No, estamos creando un nuevo entry point en ella, estaría creando un nuevo entry point en ella, que hoy no existe, pero esa es mi preocupación.
Yo creo que si no está ahí, porque de hecho es un componente de plataforma y ¿será que hace sentido poner una funcionalidad en un componente tan importante que tal vez no sabemos si va a continuar? Si aceptamos esta cuestión de dudas y de no tener una solución ideal y temporaria, yo pondría entonces el componente de la BU, porque la idea es que estamos haciendo algo y no tenemos certeza de si es el mejor camino para reaprovecharlo.
Bueno, vamos a B.U. y tal vez mañana aparezca un escenario de otro producto y decimos que ahora tenemos que resolver este débito técnico, si no lo vamos a replicar. y ahí acho que tira un poco del riesgo de estar en un sistema de localization, por ejemplo.
concordo.
Yo iré prescindiendo. Ahí voltamos para otro lado.
Por el momento, sí. No, bien. ¿Vuelves a la copa? Lo dije, por el momento. Porque así, estamos haciendo algo temporario. Como es temporario, tal vez podamos estar con miedo de poner algo en la aplicación que no es el futuro. Entonces, ¿no podemos poner un componente de ABU dado que es un camino que tal vez no vamos a aprovechar?
Eso. Ah, bien. Tenía dicho que era a propósito. ¿Entonces volvemos a propósito? Pensé, nosotros hemos discutido hasta aquí y volvemos al comienzo. ¡Chao!
Yo también estoy de acuerdo, no hay problema. Cuando entendemos que tenemos un escenario que podemos hacer de una forma o de otra. genérica en la web application, a gente se transfere para allá, cuando se tenga algo aquí, ¿no? Así es. Yo particularmente, yo no veo, yo no veo esa necesidad, ¿no?
genérico. Yo creo que estamos intentando apagar el negocio para dejarlo genérico demasiado, siendo que tenemos un senado caótico de muchas cosas que está despatronizando, no te acredites. Va a demorar mucho tiempo para despatronizar muchas cosas. No va a ser rápido para nosotros para usar la adquisición de entrada de Ligia Norteña, ¿sabes? Entonces, yo no me preocuparía tanto con eso de ahí, ¿sabes? Yo me preocuparía más en poner las cosas en un punto único, tal vez, y centralizar, ¿sabes? Si estamos pensando en ese punto de ahí, ¿sabes?
Y de formas diferentes, cuando están separados, crecen de forma diferente. Ahí es peligroso. Yo también iría a Lapland. Por mi gente, yo crearía el ejército Lapland.
Es más fácil estar allí y después mover el Auto Action para allá y vamos a acabar moviendo consignada también y va a quedar un cantinho de sujeiro, nosotros solo necesitamos organizar bien esto dentro de la lab, ¿no es así? Sí, ese es el punto que yo quería decir.
Como decía Renato antes, de todas formas iríamos hacia allá. El volumen va a crecer cuando venga Roma, también va a usar más, Alap y tal, siendo que ahí va a tener toda esta cuestión de... las llamadas externas, va a llamar RDA, va a llamar Service, va a llamar todo allí dentro de la lápida. Exactamente, esa es mi preocupación.
separé infra, separé SQS, separé todo, está todo dentro de un paquete. Si yo quiero mañana sacar este paquete y llevarlo a otro lugar, yo puedo llevarlo a otro lugar. Lo que yo creo que es malo hoy es usar la V1 en el medio del código de los controles y poner un control de creación de Acquisition en el medio de la misma pasta con todo. O poner un dominio adicional que es específicamente para la creación. Eso es lo que yo creo que es malo.
Creo que tenemos que pensar en la organización del código. Yo voy a intentar estructurar la documentación para que podamos debatir. Solo para esta creación, solo para recapitular, vamos a crear una lápida en la lupa de queso. que va a intentar estructurar de forma separada, una barrera para no confundir con los pacotes del B2, y ahí va a crear una toque sólo para discutir con Batero Martelli en la implementación de facto.
Pero vamos a empezar a colar, ¿vale? Y solo un punto antes, para destravar también, la primera versión de esta entrega va a ser una sugerencia, va a ser solo un endpoint para crear un... una lápida, cualquier lápida genérica, solo para que tengamos un poco de oferta y conseguimos el flujo que necesitamos, ¿de acuerdo? Entonces, no escuche con PR, que va a haber un PR, que va a haber algo...
inserir en la lápida, solo con el producto y la operación y algunos datos simples para seguir. No, tranquilo, pero creo que el punto es importante. Solo tenemos un paquete separado y puedes hacer lo que quieras. ¡Hasta la próxima! Es que así, por más que no sabemos, no sabemos realmente si va a ser ese camino y tal, pero una cosa sabemos, Topap tiene para varios productos, así como restructuración también tiene para varios productos, ¿no?
Así que mínimo ya estamos indicando que algo está padronizado. El problema es que si lo colocamos en el producto, va a pasar como en Alto y Home hoy. Cada uno tendrá una idea diferente y no se comunicará nada. tendremos dos códigos totalmente aleatorios creciendo, separados. Si al menos nos forzamos a comenzar a tener las dos y intentar ajustar y ver, nos sentiremos más y intentaremos...
encajar una cosa semellante a otra. Pero empezamos a pensar en esta nomenclatura que está aquí en la predicción, que es Topap, y estamos diciendo que es Topap, pero es reestructuración. La situación, hay algunos tipos que pueden ser refinanciamiento... El tema de los rendes, Marcelo, va a decir que no es más topache para que todo el mundo lo entienda.
Vamos a rebajar tu app.
va a resolverse, porque así, o a gente adota la nomenclatura que el negocio utiliza.
O vamos a salvar enteramente en el código con la nomenclatura correcta y ignorar el negocio. Pero al menos TEC está usando esa misma lenguaje, porque es difícil pasar para el producto, pero al menos TEC está... Porque está confundiendo el propio equipo aquí.
Por ejemplo, creamos una operación en la AP con un aditivo, que es un tipo de restitución. La operación es la restitución. Sí, un poquito. Todas las operaciones están salvas allí. Podemos tener una parte de documentación allí, que explique qué es cada uno de ellos, la numeratura correcta, cómo deberíamos llamar, ¿sabes?
y nosotros divulgamos eso en el Prodotechnology y en los fóruns, que la nomenclatura correcta es esa para que la gente se sienta. Yo creo que es difícil llevar eso a negocio. Negocio podemos llevarlo a algunos fóruns, pero es difícil sacar el vice de todo el mundo y hablar.
Y otra, cambia la lideranza, cambia el nombre. Ellos inventaron Topap, ¿cómo se dice? Quitados. Antes era Volta Conmigo, y Quitados. Volta Conmigo ya era un nombre esquisito. Entonces inventaron Quitados. Pesca, ¿verdad? El papiquita, en fin, toda la lengua. La gente se llama Repetition, y el otro se llama, no sé, hay nombres para todo. Fuimos por este camino de intentar bajar la nomenclatura por la lengua jumbícola, pero sólo había problemas.
No, está bien, ya que te he pasado el código... Voy a tener que cambiar de nomenclatura de las cosas cada seis meses. Es verdad. Juega un DDD pobre. Beleza Beleza Obrigadão Obrigadão mesmo E aí destrava a gente aqui.

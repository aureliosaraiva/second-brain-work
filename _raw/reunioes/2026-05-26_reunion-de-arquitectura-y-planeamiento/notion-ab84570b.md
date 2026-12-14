Here is the result of "fetch" for the Page with URL https://app.notion.com/p/36ced3be185b8040839fead4ab84570b as of 2026-05-26T14:04:17.750Z:
<page url="https://app.notion.com/p/36ced3be185b8040839fead4ab84570b">
<ancestor-path>
<parent-page url="https://app.notion.com/p/36ced3be185b8064ad83e8a020a082ff" title="Stack de tecnologia e reorganização de times — 26/05/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Reunión de Arquitectura y Planeamiento** <mention-date start=\"2026-05-26\"/>"}
</properties>
<content>
<empty-block/>
	### Acciones y Próximos Pasos
	- [ ] Daniel revisar y resolver la discusión sobre tecnologías y autenticación de Acreditas [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804682e8de7085860945] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80b39b50fe2cf086f84a]
	- [ ] Aurelio consultar con Thiago sobre la necesidad de crear una nueva aplicación y las restricciones de stack [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8040b27ee1c9c4bfd7c0] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80d4b81ee3088413c993]
	- [ ] Equipo migrar a Postgres en lugar de MySQL [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80cfa428cc475048ebea]
	- [ ] Aurelio escribir mensaje para personas nuevas sobre restricciones de tecnología [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80e7915dd8fc5553d6ea] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80ab81c7d7e714993c28]
	- [ ] Coordinar reunión excepcional a las 3:30 PM o 1:30 PM con Tati y Ronaldo para wrap-up del proyecto [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8001b2a8de6820ba228a] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b808797b8d4cbf8c6e293] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8030afdade1fd028ceed]
	- [ ] Preparar slide de estatus para reunión de arquitectura del viernes [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80c18326dd4ceeb874f5]
	- [ ] Establecer cadencia regular de reuniones de estatus [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8001b2a8de6820ba228a] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80abaab4d0ce73e2b32c]
	- [ ] Transferir proyecto del repositorio antiguo de Casas al nuevo [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804f93b6e56b8e868736] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8037be3cd406bf292b95]
	- [ ] Bloquear creación de nuevos repositorios en organización antigua [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8037be3cd406bf292b95]
	- [ ] Iniciar en junio el planeamiento para trabajo de Home/ROME en Q3 [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80948a1ed98e3915e359]
	- [ ] Acelerar conversación con Tati, María y equipo sobre backoffice y AI [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80e99922dc945364d428] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80de8c48e8473a9ba74c]
	### Decisión sobre Stack de Tecnología para Nueva Aplicación
	El equipo quería crear una nueva aplicación en PHP usando Laravel con MySQL y autenticación personalizada, no de Acreditas [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b807ebf14e806f58568d3] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8068837fc6e9a0076c0b]. Se identificaron varios problemas con esta propuesta:
	- PHP no es un stack soportado en el core, solo se soportan Ecloud Flare y Eclid.jwt para autenticación [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80b39b50fe2cf086f84a]
	- Preocupaciones de seguridad: exponer PHP en VIP y GATE representa un riesgo de vectores de seguridad para todo Acreditas, no solo para el equipo [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80b79e40db5fe4d0757b]
	- Falta de personal de DBRE para dar soporte a bases de datos más caras [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80b39b50fe2cf086f84a]
	- PHP está en modo de mantenimiento con viajes de baja en Acreditas [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b803f9659ca93913e9257]
	**Decisiones tomadas**:
	- Postgres será aceptado como modificación mínima, especialmente con Laravel que tiene ORM [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80cfa428cc475048ebea]
	- Laravel puede ser tolerado por ser parte del stack del equipo, pero no habrá una segunda ocurrencia [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80cfa428cc475048ebea] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b803f9659ca93913e9257]
	- Aplicaciones nuevas deben estar dentro del hall de cosas soportadas; si era Node y Node es soportado, debería reescribirse en Node [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b803f9659ca93913e9257]
	- Necesita clarificarse si es base de usuarios nueva, interna o de clientes, y cuál es el problema específico con autenticación [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8034941dccf760f19477] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80c5a13ce5142221f5e8]
	### Preocupaciones de Seguridad y Estandarización
	Se discutió la necesidad de estandarización y convergencia de tecnologías [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b801ab1f2f1c65e970a38]:
	- Ya se aceleró la parte de seguridad con DotNet Core, pero necesita converger también a Kotlin [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b801ab1f2f1c65e970a38]
	- Para Seguros, primero hay que hacer la transformación de arquitectura en .NET mismo, luego actualizar de Platinet Framework a Core [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80229781da811942593a]
	- Una vez estabilizada la nueva arquitectura, se pueden iniciar reescrituras de .NET a Java usando IA [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80e5996ff631befe854b]
	### Reorganización de Equipos y Recursos
	**User Assets y AI Factory**:
	- David será cedido a AI Factory, dejando User Assets con una sola persona [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804bb702ca2dd19dcdb0]
	- No tiene sentido mantener un equipo de un solo desarrollador [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8044bdf3ea955b293c90]
	- **Decisión**: User Assets se integrará al equipo de orquestación [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80b69cd2ebf4542c7a22]
	- Con la estabilización del orquestador, habrá más espacio para mirar a otros dominios core [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80b69cd2ebf4542c7a22]
	**Portal de Operaciones**:
	- Para Q3, se propone deshacer el equipo de Portal de Operaciones como equipo dedicado [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80dfb745d6f8ba239ab8]
	- El esfuerzo se pondría dentro de implantación [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80dfb745d6f8ba239ab8]
	- El foco será poner cosas dentro del portal más que evolucionarlo [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80dfb745d6f8ba239ab8] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80598debf0421108f7b5]
	- Se necesitará mantener coherencia de componentes internamente [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80598debf0421108f7b5]
	**Consolidación de liderazgo de producto**:
	- Tati se concentrará tanto en orquestación como en implantación, que hoy están divididas [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8039b26cfda11d9ca266] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80cab266d5f7c8e3c544]
	- Esto ayudará a crear un movimiento en bloque más organizado [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80cab266d5f7c8e3c544]
	- Lucas será reasignado a carta de crédito [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80a3b9d6c6ab28a74dd4] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b8039b26cfda11d9ca266]
	### Planeamiento Q3/Q4 y Metas de APIs
	**Objetivos de Home/ROME**:
	- Se estableció meta de 5% para Home, subiendo desde el 1% propuesto inicialmente [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80d78ffee2f1d5dc7af7] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80d3aad2e6fd77f577bc] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80ad956ee0d658d9b5e5] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80d5a27ddceec0ada670]
	- El plan es hacer planeamiento en Q3 e iniciar trabajo en Q4 [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80d3aad2e6fd77f577bc]
	- Conversaciones con Gabi y Mazuki iniciarán en junio sobre el planeamiento [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80948a1ed98e3915e359]
	- Se requerirá split del equipo para ver ROME [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b806baf91f6e265f94520]
	**Premisas para ROME**:
	- Todo se hará con base en componentes que ya existen [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b803ead59d575ece2d032]
	- Habrá adaptaciones necesarias (ej: upload de vistoría de ROME) [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b803ead59d575ece2d032]
	- La idea es seguir exactamente el mismo modelo y aprovechar al máximo lo construido [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b803ead59d575ece2d032]
	- Se necesitará al menos un dev de ROME y un PM con contexto [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80a9a227c8bfe0a2d672] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b807dad71dc370abac52e]
	**Desafíos**:
	- Hay riesgo de interrumpir la entrega de Autofacket [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b808da509e2c8199fbd50]
	- No existe perfil Oro en Vomit, aunque hay segmentaciones que podrían tener sentido [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b808da509e2c8199fbd50]
	- Tati no puede dividirse con Home ya que está sobrecargada [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80579fc6d888c722a5eb] [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80a3b9d6c6ab28a74dd4]
	- Se necesita acelerar el token maxing del resto del equipo para ser al menos 50% de uso de AI [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804ab6acf4e776d3cb35]
	### Backoffice y AI
	- Personal está poniendo apuestas en que con AI de backups no se necesitará el portal de operaciones [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80de8c48e8473a9ba74c]
	- Esto es una experimentación y no se puede depender de ella para decir que backoffice no existirá a fin de año [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80e99757dc84d41cbf92]
	- El esfuerzo en backoffice debería ser el mínimo posible debido a la incertidumbre del futuro [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b807ebc31d936165d01c8]
	- Actualmente están integrados 100% con aplicación V0 porque trabajan solo para Autofin [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b807ebc31d936165d01c8]
	- Para AutoX se necesitarán cambiar las estructuras [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804bb702ca2dd19dcdb0]
	### Cuestiones de Proceso y Gobernanza
	- Thiago es considerado júnior para estas decisiones y no está recibiendo suficiente acompañamiento [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80c08a63fc60788c8ad3]
	- Ahora que ocupa el lugar de manager, esto debería mejorar [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b80c08a63fc60788c8ad3]
	- Se identificó que cuando compraron Casas, heredaron un GitHub que necesita más atención [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804f93b6e56b8e868736]
	- No se deberían estar creando nuevas aplicaciones en ese repositorio [^https://www.notion.so/36ced3be185b8064ad83e8a020a082ff#36ced3be185b804f93b6e56b8e868736]
<empty-block/>
	<empty-block/>
<empty-block/>
	Yo estaba viendo aquí, tratando de aprovechar... Homify está dando una de... Juan se abraza con...
	Bueno, es bueno que comentes eso, porque yo iba a preguntar, Daniel, Ritchie te mandó que estábamos aquí dependiendo de este comité, ¿puedes dar una vista? Y yo fui a ver una DR, y vi que estabas en la discusión de esa DR. No tuve tiempo para profundizar en ella, sobre lo que parecía ser algo sobre diferentes tecnologías de Acreditas, pero no pude parar para leer.
	El punto es que los chicos querían una nueva aplicación
	que en PHP usando MySQL y con autenticación no de Acreditas, usando una autenticación propia de Laravel. No sube la aplicación PHP de Acreditas más, es Kotlin o Node Y los chicos subieron... Ah, queríamos una autenticación propia aquí que sería más trabajoso crear una autenticación integral con Acreditas
	Pero hombre, para el núcleo solo se suportan dos tipos de autenticación, el Ecloud Flare o el Eclid.jwt. ¿Por qué estás queriendo una aplicación para exponerla públicamente? Y ahí hay un banco de datos. ¿Por qué querrías subir un banco de datos más caro, si no que no hay nadie en DBRE para dar un apoyo más caro? Entonces, tenemos algunos problemas en ese punto. Por eso hay una cred ahí. Vamos a quedarnos laboriosos.
	La parte de PHP y Laravel, yo no sé, yo tendría que avaliar porque, al final de cuentas, es la stack de ellos. Si tiene sentido dentro de su stack lo que están haciendo allí... Espera, a ver si no me estoy confundiendo. HomeFin es el que ya estaba en PHP, ¿no?
	La parte del post, Tigres, yo entiendo que es una cosa que necesitaría de poca adaptación del lado de ellos para... para que estemos dentro de la especificación la cuestión de la autenticación realmente...
	va a subir al núcleo, va a ser expuesto a VIP y a GATE cualquier falla de seguridad que ustedes pongan en el PHP, en una camada siempre dedicada a ustedes ustedes están expondiendo a acreditators, ustedes no están expondiendo solo a ustedes ¿sabes? y ahí sucede, el PHP es uno de los índices grandes de vectores de seguridad ¿quién va a mirar para eso?
	nosotros no estamos mirando para eso y ahí es... Es complicado, ¿sabes? Inclusive, este es otro punto en el que necesito tener otra conversación sobre seguro. Bien, ya aceleramos la parte de seguro con DogeNet Core, pero necesitamos estancar, ¿no? Bueno, estábamos haciendo estancar allí, pero necesitamos empezar a convergir para Kotlin también, porque si no, no podemos padronizar esto también.
	No, yo concuerdo contigo, pero en Seguros yo creo que vamos a tener que hacer esta transformación de arquitectura primero. en .NET mismo, y ahí en la secuencia, yo creo que tuvimos una buena experiencia de actualizar. de Platinet Framework para Core. Ahora podemos empezar a pegar algunos servicios una vez estabilizada esta nueva arquitectura.
	y comenzar algunas iniciativas en paralelo de reescribir usando IA de .NET para Java, que yo creo que el camino va a ser mucho más corto.
	Es lo que hacemos internamente, creo. Siempre va a ser un ambiente para los primos aislados, intentando integrarse en la familia. No, pues es... Ellos tuvieron que reescribir una aplicación que estaba en Node, antigua y no estaban conseguiendo actualizar, tuvieron que crear una aplicación nueva. Bueno, pero entonces ellos se actualizaron y salieron de Node, que estaba en Node antiguo. ¿Tuvieron que crear una aplicación nueva?
	¿Por qué? ¿Para qué? Yo voy a... Sí, tío. Es foda, tío. Esas cosas. Voy a checar esto con Thiago, porque esto también no llegó para mí, de que necesitamos hacer una nueva aplicación y tal. Esto es algo que estoy descubriendo ahora. que la cosa ganó su proporción. Te voy a poner en la pantalla, para que puedas leerlo. Está bien, pero mi primera impresión, ¿vale?
	Postgres creo que es una modificación mínima, aún más con Laravel, que tiene una camada de ORM por detrás. no debería tener una feature exclusiva de MySQL que impediría de usar Postgres. Entonces, vamos a eso. ¡Muévanse a Postgres! La cuestión de Laravel, creo que podemos tolerar eso.
	por cuenta de la stack de ellos, pero no hay una segunda ocurrencia de esto. A partir de ahora cualquier cosa, inclusive esta, tendremos que tener un plan para... Si es una nueva aplicación... y era en Node, y Node era soportado, debería haber sido una nueva aplicación re-inscrita en Node. Tenemos que estar dentro del hall de cosas soportadas. PHP es manutención, ¿no acreditas?
	con viajes de baja. Y la tercera, la de la autenticación, yo creo también que... solo necesito entender, ¿es una base de usuarios nuevas, es una base de usuarios internos o es una base de usuarios de clientes...? ¿Y dónde está el problema? Si la cuestión está en la cuestión de los tokens, si la cuestión está en el hecho de ser una base...
	una base separada de usuarios o la tecnología que fue usada para implementar sesiones. Creo que esa es la cuestión.
	¿Cómo así? ¿Pero qué es este GuliGulis das Venturas? Cuando compramos a Casas, cuando compramos a Casas, reanudamos este GitHub que colocamos en la interfaz. Sólo se daba más atención a lo que estaba ahí. No era para crear nuevas aplicaciones.
	Voy a entrar al nuevo repositorio y después voy a ver para bloquear el nuevo repositorio, porque no debería estar creando más cosas allá, ¿verdad? Sí, pero eso también debería ser trivial. Sí, debería ser trivial. Transferí el proyecto de allá para acá, menos que ellos vengan con, ah, pero ya teníamos un build allí, todos los hooks configurados, no sé qué.
	Sí, lo que es un poco extraño es que, teóricamente, si ellos están en el núcleo... que su núcleo funcione con otra organización, con otra org.
	Quedé en esa duda, si el juego funciona o no. Voy a aprovechar estos 15 minutos para hablar con usted de otra cosa. Yo intenté aprovechar nuestra media hora porque mi agenda está terrible. Hasta muestro aquí para que puedan compartir mi dolor. Esta es una de las grandes dolores que tengo aquí en Acreditas, especialmente en este momento.
	en este momento de transformación que estamos viviendo.
	Muchas gracias.
	Pues...
	Ok, beleza.
	Este es mi día de hoy, pero no se puede ver aquí porque hay una...
	¡Gracias por ver el video! Hay un entrenamiento en un rato, hay mucha gente que está haciendo este entrenamiento ahora. Intenté juntar, aprovechar el alineamiento del universo que no existió y juntar a ti. a Tati y a Ronaldo para que hagamos lo que? Algo que creo que funcionó muy bien. Ayer tomé un gran dato rápido con el personal de seguros de cómo fue lo que hicimos.
	y pedir al congreso un slide de estatus para nuestra reunión de sexta fera.
	Exactamente aquí, en el manfrío de arquitectura. Y yo también quería hacer esto y aprovechar para establecer una cadencia que usted había pedido que hiciéramos. Así que voy a asumir eso. ¿Será que, excepcionalmente, este 3 y medio, si lo conseguimos con ellos, podríamos hacer esta conversación?
	¿Estáticos y próximos pasos del proyecto para generar esta presentación y esta base de conocimiento? Sí, voy a intentar con ellos, así que... Es difícil que Tati no lo haga porque está en esta nueva autoactividad. Cuatro horas, ¿es demasiado tarde para ti?
	¿Excepcionalmente? ¿Meia horita? ¡Puede ser! Voy a ver si puedo reunir a todo el mundo aquí. Es la única hora en la que puedo. O esto, o lo que hacemos aquí, el 1.30 también es otra opción, pero va a depender de ellos. Voy a dar estas dos opciones aquí.
	Y para que hagamos un wrap-up y ya comenzamos a establecer esta cadencia.
	Y eso era todo, ¿y qué más quería hablar contigo? Me acordé, pero olvidé. Creo que estas dos eran las principales. Entendí la cuestión que llegó a Daniel para que la mirara. Yo voy a ver si ahora me envolvieron.
	Voy a tener que llamar a Thiago para preguntar sobre esto.
	Si él no sabía que teníamos estas restricciones, ahora tengo que decirle que lo tenemos y que... No sé, yo estoy... Tiago está... Creo que él es un poco júnior para estas cosas y yo no estoy conseguiendo estar cerca de él. Ahora que toca en el lugar de manager, creo que esto va a estar un poco más...
	He pasado mi preocupación con Tiago Butoca, creo que esto va a empezar a entrar en el plomo mejor. Espero que algo así como lo que sucedió en Home Fin no suceda de nuevo. No, tranquilo. Ah, yo también voy a escribir una mensaje.
	para personas nuevas que no saben sobre ello.
	Bueno, creo que eso es todo. Otra cosa que tenemos que hacer, y ya lo dije el sábado en la reunión de iFactor, es una cuestión de comenzar a mirar para... Y voy a llevar esta conversación con vos, Tati, yo y María. Creo que, más que Dekker, es María con Backoffice.
	es donde el personal está poniendo la mayor parte de las apuestas que, ah, pero con un AI de backups, no vamos a necesitar de... de... el portal de operaciones y toda esa cosa, ¿verdad? No sé cuánto tiempo tienen para que comencemos a hablar en serio sobre esto. Creo que es bastante distinto.
	está como innegociable. Tenemos que tener para poder hacer el proceso de migración. Yo no puedo depender de una experimentación, de una frente de IA, para decir que el back-office no va a existir en el final del año. O sea, es una experimentación que yo no sé.
	Puede ser que lo que tenemos que hacer, como comentamos en la reunión de SES, cuál es el esfuerzo que voy a poner para hacer este back-office. Debería ser el mínimo posible porque yo no sé el futuro. Y el otro punto que comenté, es que están integrados con la aplicación V0. 100%, porque están trabajando solo para Autofin, que está usando la aplicación V0. Entonces, ya tenemos una discrepancia de mudanza de lo que el proveedor de BackOffice debería estar haciendo. Por ejemplo, funciona muy bien para Autofin, porque...
	para experimentación, testar las lentes, testar los modelos y todo lo demás. Pero cuando quisiéramos hacer esto para AutoX, vamos a necesitar cambiar las estructuras. Hablando de cambiar las estructuras, no estoy con él fácil aquí. Le pedí a Ronaldo que me mandara. Vamos a ceder más a una persona para AI Factory, que es David. Es una persona que es de alto fin, que no estaba mucho tiempo en User & Assets.
	y vamos a estar con una persona solo en Xeron Assets. Creo que no hace sentido tener un equipo de un solo desarrollador. La gente ha estado hablando bastante sobre Builders, cada vez más tendremos un equipo de dos personas, un producto en Dev. Vamos ya de repente a experimentar. Gente, gente, no está pronto. Aún más con dos dominios grandes para reducir para una persona y un PM que aún no produce código.
	No se puede pensar en eso. Entonces, nuestra solución fue integrar Easern Assets para el dominio del equipo de... Porque yo creo que con la estabilización del orquestador, tendremos más espacio para mirar hacia adelante. para estos otros dominios core. La mejor solución que encontramos, hablando con Ronaldo y el equipo allí, fue en un primer movimiento mover a User Assets para dentro del equipo de orquestación.
	Y creo que tendremos que hacer otras cambios. No veo a un equipo de... del portal de operaciones, de Customer Journey Tools, como un equipo aislado por mucho más tiempo. Yo creo que después de que hicimos esa casca de... de las decisiones asistidas, vamos a estar mucho más en nuestro camino crítico, ayudar a poner cosas dentro del portal de operaciones.
	de lo que evolucionaba su framework. ¿Cuál es mi idea? Hablé con Mazuki, con Gabi... No necesitamos hacer esto ahora, pero creo que para Q3... haría mucho más sentido deshacer al equipo de Portal de Operaciones como equipo dedicado, poner ese esfuerzo dentro de la implantación.
	Y ahí vamos a hacer esta punta entre las cosas que necesitamos poner de autos y de home en el portal de operaciones, porque va a ser mucho más sobre poner cosas dentro del portal que evolucionar el portal. Tendremos que mantener la coherencia de los componentes, pero eso se resuelve internamente. Podemos tener un responsable.
	En fin, a ver cómo se hace.
	Y, para concluir, otra mudanza que vamos a necesitar hacer para el segundo semestre. En las discusiones de APIs que tenemos, que pusimos altos en 90%, Yo pensé que simplemente dejar Home en cero y asumir que no podíamos hacerlo ese año sería una pésima política de ambición, de decir ambición.
	y jugué un porcentaje allí. Yo pensé, para decir que estaríamos, y yo expliqué esta lógica que apliqué para Forcano, un porcentaje es el teto de lo que estamos haciendo ahora en Altos después de un trimestre entero de trabajo. Si hiciéramos algún trabajo en Q3, el planeamiento y comenzar algo en Q4, yo creo que llegaríamos a Roma en Q4, podiendo tener algún número.
	Entonces él hizo un top up en nuestro número y jugó para 5%. Debemos acelerar, ya comencé a hablar con Gabi y Mazuki, para que ahora en junio comencemos a hablar sobre el planeamiento de lo que vamos a hacer. ¿Qué trabajo empezamos a hacer en Roma? Va a ser apretado, pero hay que ser audaz, ¿no? Eso es todo.
	que va a ejecutar. porque creo que tendremos que hacer un split de parte de ese capacete para ver a Romi.
	Y ahí tendremos que pilotar porque no estamos quedando con más gente. Tendremos que acelerar en el token maxing del resto de la gente para... para ser al menos el 50% de Aurelio en el uso de aire. Y entonces tenemos que poner el gargalo en el producto, porque no podemos ser...
	La implementación no digo que va a ser trivial, yo entiendo la necesidad que tenemos por debajo de los panos, principalmente en el back-end de las cosas. Pero no hay otra alternativa. O eso, o ser sustituidos en el proceso.
	Eso es todo, ¿verdad? Eso es todo, ¿verdad?
	Yo sé, yo sería más...
	Yo retiraría a Rommel, eso debería estar bien, ¿verdad? Yo prefiriría comunicar que no vamos a hacer nada de Rommel.
	¿sabes? Más que... Más que nosotros hacer eso, ¿no? Porque tenemos el riesgo de interrumpir la entrega de Outwacket, ¿no? Y... Realmente no está grabado, porque... No existe el perfil Oro en Vomit.
	de algunas segmentaciones que podrían hacer sentido dentro de eso. Entonces, no fue así 100% vamos a agradar con los números, no. Yo intenté algún embasamiento para propor ese 1%, El Topap fue Ricardo y él dijo, vamos a ir conversando, si llegamos al 1%, no, yo lo llamé Topap porque lo intenté mucho. Topap y Home Act es imposible.
	No, no, no, no. Hoy, actualmente, no es posible. Es que yo llamé de top up el colocado de 1 para 5. Y él dijo así. Vamos a ser inspiradores si conseguimos llegar al 1% y estamos en el camino de crecimiento. Está muy bien, pero vamos a poner un número inspirador y desafiador.
	No puede ser Tati, Tati no puede dividirse con el home, si Tati divide con el home, ella va a dejar los platos caídos en el home, ella ya está sobrecarregada con el cuidado allí, ella no lo percibió, pero es mucha cosa para ella querer tocar CCB MAM y otras cosas.
	Ella no lo percibió. Y en realidad ella está pidiendo más, ¿sí? Entonces, si ella está sobrecarregada, creo que no parece ser la evaluación de ella y de Mazu y de Gaby. también va yendo para otras cosas. En estas movimientaciones, una cosa que yo creo que salió bien es que Lucas iba a estar sobrando, iba a estar solo con Catteliot.
	y luego Lucas va a la carta de crédito para enfocar en la carta de crédito, si no me equivoco. Todo esto es confidencial, estamos hablando de 15 minutos atrás, ¿verdad? Así que creo que lo que va a suceder, en realidad, es que Tati se concentrará tanto en la parte de orquestación
	en cuanto a la parte de implantación, que hoy está dividida. Y creo que esto también nos ayudará a crear un movimiento en bloco más organizado.
	Hoy, ya, desde el comienzo.
	Pelea y pelea y pelea.
	Vamos a ver aquí. Entonces yo tenía eso en la cabeza, que era Lucas. No, Lucas estaba en Assets, ¿verdad? No, disculpe. La movilización es que con... Me he confundido. Es que con la ida de User in Assets para dentro de... y ella pasa a mirar para eso también.
	Ah, ok. Estoy concentrando más la atención de Tati dentro del todo de la arquitectura. Tendríamos que tener un PM que conociera a este tipo de homies. Pegar a alguien crudo... Pegar a alguien crudo... Estamos poniendo nuestra cabeza en la guillotina. Esa es la cosa, ¿verdad? Necesitamos, al menos, un déficit de hombre con el contexto. No podemos asumir que nuestro equipo aquí es totalmente alto.
	va a entender, entonces vamos a tener que tener al menos un DEV de ROME y vamos a necesitar un PN para hacer eso eso lo conseguimos con votaciones, creo que hay gente de ROME allí Y no veo muchos problemas. Y... ¿Qué quería decir para terminar? Hablar de esta historia de... Ah, sí. Y entonces...
	La premisa absoluta de este equipo de ROME es que todo va a ser hecho con base en los componentes que ya tenemos aquí. Excepto, probablemente, una otra variante, que vamos a tener que tener, no sé, un upload de vistoría de ROME, va a ser... un laudo que se va a submitir de algún lugar. Hay estas adaptaciones, pero la idea es seguir exactamente el mismo modelo y aprovechar al máximo todo lo que construimos.
	¿Vamos a las próximas? Sí, vamos a las próximas. Vale, voy a sacar esta para que continuemos con este discurso y establecer ese beat. Está bien. Beleza. Tchau, tchau.
</content>
</page>
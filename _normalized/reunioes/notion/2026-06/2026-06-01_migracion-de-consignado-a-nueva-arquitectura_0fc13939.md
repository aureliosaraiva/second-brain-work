---
title: Migración de Consignado a Nueva Arquitectura ‣
date: 2026-06-01
datetime_madrid: "2026-06-01 18:06"
datetime_brt: "2026-06-01 13:06"
source: notion-meeting-notes
notion_page_id: 372ed3be185b80d2b346c5380fc13939
notion_url: "https://app.notion.com/p/372ed3be185b80d2b346c5380fc13939"
series: Avulsa
type: Alinhamento
language: ES
topics: [Consignado, Arquitetura, Orquestração, Nova esteira]
people: []
has_summary: true
has_transcript: true
transcript_words: 3422
raw: _raw/reunioes/2026-06-01_migracion-de-consignado-a-nueva-arquitectura/notion-0fc13939.md
raw_id: reu-2026-06-01-migracion-de-consignado-a-nueva-arquitec
---

# Migración de Consignado a Nueva Arquitectura ‣

## Resumo

### Acción Items
- [ ] Carol: buscar y compartir la planilla centralizada de Tati Nogueira con roadmaps de componentes
- [ ] Aurelio: compartir el Figma con todos los componentes en desarrollo
- [ ] Malú: agendar conversaciones con PMs de plataformas después de recibir la documentación
- [ ] Equipo: crear workflow actualizado de Consignado en Miro basado en el código actual del BPL
- [ ] Equipo: realizar descubrimiento técnico para entender el esfuerzo de migración del orquestador
- [ ] Equipo: completar migración de Consignado a nuevas plataformas antes de fin de año
### Contexto y Estado Actual
- Nalu presentó hace dos semanas la nueva arquitectura desarrollada para Auto, haciendo comparativo con Consignado
- Consignado está 80% adherente a la nueva arquitectura, con meta de llegar a 90% para fin de año
- Consignado ya utiliza todos los componentes de plataforma como fuente de verdad: Person, Document, Log Application
- La interfaz fue diseñada desde el inicio con estructura de componentes reutilizables (documentoscopia, biometría, contrato)
### Componentes a Desacoplar
Los siguientes componentes están customizados dentro de Consignado y necesitan migrar a componentes reutilizables de plataforma:
- **OTP**: código customizado que debe reemplazarse por componente reutilizable
- **Datos bancarios**: necesita usar el componente widget en lugar del código apartado actual
- **Direcciones**: probablemente se transformará en componente para reutilización
- **Propuestas**: código dentro de la interfaz que debe extraerse para usar widget de plataforma
Esta migración reducirá la complejidad de Consignado en aproximadamente 80%, ya que los equipos específicos serán responsables de cada componente
### Consideraciones de Experiencia de Usuario
No es posible unificar completamente las experiencias de interfaz entre productos debido a diferencias fundamentales:
- **Alto**: muestra valor y opciones de parcelas de inmediato
- **Home**: habla de valor aprobado primero, después de plazos y parcelas (ticket medio más alto)
- **Consignado**: tiene ticket medio menor, la elección de propuesta ocurre antes (en experiencia CTPS)
Diferencias adicionales específicas de Consignado:
- Edición de propuestas y seguro prestamista diferentes a otros productos
- Próxima llegada de garantías (porcentaje de verba rescisoria y FGTS)
- Componentes de propuesta se mantendrán separados (first-law y reestructuración son demasiado complejos para unificar)
Aunque las interfaces gráficas no pueden unificarse, el sistema interno puede estandarizarse con presentaciones diferentes por producto
### Timeline y Priorización
- **Q3**: No viable para migración debido a implementación de garantías hasta mediados de julio
- **Q4**: Priorización sugerida para migración a nuevas plataformas
- **Meta**: Consignado debe estar en nuevas plataformas antes de finalizar el año, aunque no es urgente para este momento
### Migración del Orquestador
El orquestador es identificado como el punto central para reducir complejidad y traer flexibilidad necesaria:
- Consignado tiene orquestador propio con nivel de flexibilidad limitado comparado con nueva arquitectura
- Nueva orquestación ejecutará políticas para determinar qué pasos estarán disponibles para cada cliente
- Existe equipo dedicado al orquestador que actualmente se enfoca en Auto, pero será responsable también de Consignado
- Equipo de Consignado deberá adaptar su base para reaccionar a eventos del orquestador
- BPL actual quedará reducido a aproximadamente 10% después de migración correcta
### Flexibilidad de Jornada
Discusión sobre reducción de jornada de contratación para públicos específicos:
- Jornada actual de Consignado es extensa comparada con otros jugadores del mercado
- Necesidad de flexibilizar flujo para ciertos perfiles (ej: no pasar por documentoscopia)
- Esta flexibilidad estará a cargo del orquestador de plataforma, no es un orquestador tan simple como el actual
- Equipo ya tiene experiencia reciente colocando documentoscopia opcional en algunas jornadas
### Próximos Pasos
**Documentación y planificación**:
- Obtener planilla de Tati con roadmaps centralizados de componentes core
- Crear workflow visual actualizado en Miro basado en código actual del BPL
- El código es la fuente de verdad actual para entender workflows
**Conversaciones necesarias**:
- Reuniones con PMs de cada contexto de plataforma para entender encaje
- Alinear roadmaps entre equipo de orquestación y Consignado
- Incluir perspectiva de negocios en definición de reglas y workflows
**Enfoque recomendado**:
- Priorizar migración del orquestador sobre componentes de interfaz
- Hacer migración sin cambiar flujo inicialmente para validar conversión
- Realizar descubrimiento técnico para dimensionar esfuerzo antes de implementar

## Transcrição

Sí, creo que sí. Voy a poner aquí para anotar la agenda, pero ahora es lo siguiente. Quisiera hacer esta conversación con usted. porque Nalu nos llamó allí unas dos semanas atrás hablando sobre la nueva arquitectura que está siendo desenvolvida para alto y haciendo un comparativo con beneficios. El consignado ya fue construido.
Creo que es muy adherente a lo que estaba siendo planeado en una visión de futuro de arquitectura para Acreditas. Estamos 80% adherentes, pero tenemos la meta de elevar hasta el final del año. para el 90% de esta adhesión a la nueva arquitectura. Pero confieso que no sé mucho de lo que se trata, cuál es el objetivo, qué es lo diferente. Así que quería saber si podrías darnos un overview, incluso para orientarnos un poco sobre cómo podemos conducir aquí los próximos pasos.
No conseguí nada. Entonces es más una idea general. Es difícil de decir, casi que me choto el hombro.
Pero así, ella está muy atenta, muchas cosas que definimos allí, pero es difícil decir que llegamos al 90% es complicado. Porque si no, estaríamos definiendo basado en una lista de componentes y teóricamente usamos todos. Sólo no está usando el camino que fue definido después de conseguir nada.
En general, Consignado usa todos los componentes de la plataforma como fuente de verdad. Usa Person, Usa Document, Usa Log Application. Usa todas estas camadas aquí. En la interfaz del consignado, hemos creado algunas estructuras que definen el nuevo componente de la plataforma. Tenemos una jornada que es técnicamente una casca.
de componentes reutilizables. Fue diseñada prácticamente de esta forma desde el comienzo, pero en la época, por el tiempo, conseguimos enfocar en tres componentes reutilizables. Fue documentoscopia, biometría y contrato. Son componentes que simplemente inyectamos ahí adentro, pasamos con los parámetros de una application, con la propuesta,
automáticamente se resuelve todo, o sea, él sabe hacer el plug, él sabe dar errores, él sabe hacer cualquier cosa. Entonces, cuando un equipo necesita, un equipo de transferencia, necesita envolver el componente, hacer cualquier cosa de alteración, ellos lo hacen de su lado.
Esto automáticamente se refleja. un componente de consignado, sin que el consignado tuviera que hacer prácticamente nada. Entonces fue diseñado así. Entonces la alpisteira también es baseada en varios componentes de esa idea. ¿Qué no está adherente en esta parte de la interfaz? Existen algunos componentes que no hicimos por falta de tiempo y por falta de una visión clara si deberíamos o no hacer un componente a la época.
Estamos hablando de OTP. Entonces, el OTP que hoy tenemos dentro de la interfaz, es customizado dentro de la interfaz consignada. No significa que esté totalmente diferente de la estructura nueva, al contrario. Lo que hicimos en la nueva arquitectura fue tomar la misma cosa que se hizo en consignado y transformarlo en un componente reutilizable.
Sólo que lo hicimos, replicamos el código, o sea, tenemos que volver ahora al consignado y dejar de utilizar el código customizado y usar el OTP, el componente. La misma cosa tenemos para... Dados bancarios también, es un componente que recreamos y LineDB consignado es un código de tamaño apartado también.
Yo creo que también hay enderezos, es una otra etapa, y si no me equivoco en esta etapa el enderezo no lo hemos creado en la nueva arquitectura porque no lo necesitamos, pero probablemente lo vamos a transformar en un componente que va a ser reutilizado.
Y hay propuestas también, que es otra propuesta que hay en la interfaz del cliente. También está codificado dentro del propio componente de consignado. Vamos a analizar, estamos hablando de extraer estos códigos y utilizar los componentes widget de estos estatores. Esto debe dar una enxugada de complejidad para consignado, yo diría que al menos un 80%.
Porque el código va a ser muy simple, porque quienes son responsables de este componente son los equipos específicos. Si llega a conseguir nada, va a estar responsable de conectarlo. Entonces, este es el que yo creo que es el mayor desafío de estos componentes.
Claro, hay otras cosas aquí, pero yo quería escuchar de ustedes esta parte antes de seguir con el próximo tema. No, está bien, creo que se entendió. Entonces, ustedes desarrollaron etapas que ya son etapas que la esfera del confinamiento tiene, pero ahora se van a desacoplar del producto, y sí dentro de…
en el contexto de la plataforma. Así que solo necesitamos sacar de dentro de Beneficios estas etapas, una a una, para finalmente comenzar a hacer el papel de orquestador. No sé si orquestador es la mejor palabra, pero, en fin, de alguna forma orquestar el flujo y no comandar las plataformas. ¿Hay alguna documentación sobre lo que ya está listo de estos componentes? Si no tenemos la idea, ¿vamos a hacer Inersourcing para desarrollar?
¿Va a haber algún equipo que esté desarrollando lo que falta? ¿Cómo va a funcionar eso?
No sé si tengo una lista lista preparada. Tenemos un Figma con todos los componentes que estamos construyendo, que estoy construyendo en conjunto con Aurelio para dar una visibilidad más a nivel. Estoy buscando aquí en Slack porque a Tati Nogueira... No sé si es la misma cosa, pero vi un post de ella pidiendo al personal de Core Components que actualizara en una planilla única el roadmap y las entregas de los componentes.
Tal vez allí tengamos a Tati, lo que estoy entendiendo es que Tati está intentando consolidar esa visión que pidiste, Malu. ¿Cuáles son los componentes? ¿Qué está listo? ¿Qué podemos aprovechar? Voy a cazar, porque lo perdí aquí en el buraco negro de mi Slack.
Voy a cazar y lo comparto con ti. ¿Lo tienes? Creo que puede ser un buen punto de partida. Y luego, Malú, después de analizar esta planilla, tal vez debamos hacer conversaciones separadas con los PM de cada contexto para entender cómo entramos. y cómo nos encajamos en ese contexto.
Y ahí va a entrar un problema que vamos a tener que tratar de resolver, que es el Capacitor. Los componentes básicos, como datos bancarios, OTP, son básicos, o sea, es utilizar lo que ya existe, sin mucha mudanza para conseguir nada. Pero cuando llegamos a la tela de propuesta,
¿Seleccionar simulación? Esta sí, vamos a tener, tal vez, ajustes que tal vez son diferentes en relación a Consignado. Ahí, no sé, Carol, tal vez sea una oportunidad de nosotros intentar unificar las experiencias, ver si no está muy diferente, y intentar reutilizar, o...
Entendí, porque, si no me engaño, creo que había algunas cosas diferentes que el personal aplicó en la nueva tela de propuesta que no es la misma de consignado, que era algo que inclusive quería hacer en la anterior.
Entonces, creo que tal vez no podemos unificar la experiencia, y te diré el porqué, ¿de acuerdo? De los tres productos de crédito que tenemos hoy, Autohome y Benefit, aquí con Signado, los tres tienen experiencias diferentes de oferta. Y no es solo por causa de las reglas de negocio, es por causa del tipo de cliente. Voy a intentar explicar esto. Entonces, en alto, traemos el valor y las opciones de parcela.
En ROME, entendimos que ROME era igual de alto. Entendimos, haciendo varios testes, y, en realidad, como el ticket media es más alto, Es más fácil hablar de valor aprobado, hacer a la persona andar en la tienda, seguir a Laudo, porque es una tienda más compleja también, porque a veces hay tiendas offline. Y después vamos a hablar de plazos de parcelas. Entonces, la forma en que las personas interajen con el producto es diferente de alto.
de comportamiento de cliente. En consignado, también tenemos un ticket medio menor. No traemos de cara las parcelas, ¿por qué? Tenemos una habilidad en que la persona escoge, el momento en que hace la escogida de la propuesta es antes. ¿Qué quiero decir? En los tres productos tenemos diferencias en el momento en el que la persona hace la elección de seguir con esta propuesta. Alto es allí, en la experiencia, cuando ve el valor. Home es después, cuando va a hablar de contrato. Y consignado es antes, que es allí, en la experiencia de CTPS, en la mayor parte de las veces.
Creo que ese es el primer punto. Segundo punto, en Consignado tenemos varias cuestiones de edición de propuestas de seguro prestamista que en las otras no tenemos. Entonces en alta podemos editar la propuesta conforme la formalización va andando, aún no en la interfaz, pero es diferente de la edición de propuestas que tenemos en Consignado.
Por último, más o menos importante, en consignado están llegando las garantías. La persona va a poder escoger cuál porcentaje de la verba recidora y del FGTS ella consigue usar para garantía del consignado. Todavía no tenemos esta experiencia en la IEF, pero probablemente la tendremos en algún momento. Todo esto para decir que creo que en términos de experiencia no podemos...
plataformizar los fronts, la usabilidad. Porque, cuando estoy hablando de interfaz gráfica, cuando se pone en una abordación conversacional, eso cambia. Hablando de interfaz gráfica, no puedo. Ahora, Aurelio, no sé cómo ves esto desde el punto de vista técnico. ¿Es posible plataformar el componente y el frente específico? ¿O deberíamos unificarlo todo? Aquí en este punto estamos hablando solo de los componentes de FrontEnd, todos estos componentes de aquí.
producto. Só que aquí a gente que tiene widget que son centrales. ¿Por qué equivale? Mismo que el widget sea propósito, que el propósito sea de alto consignado, es importante que fique al mismo codebase, o sea, de acuerdo con el producto selecciono y mudo las características.
¿Por qué? Porque la idea es que ese componente sea delegado para un team en caso de price que la facultad te ofrece en la empresa entera, no solo de componentes de bajo nivel. Entonces, tal vez haga sentido unirnos, no intentando unir la interfaz, pero internamente nos enfocamos en la presentación diferente para cada producto en sí. Porque hay cosas muy comunes entre ellos, ¿sabes?
De acuerdo, solo en caso de oferta no veo esta padronización de interfaz, pero el sistema puede ser padronizado, no hay problema. Pero este es un componente que vamos a desarrollar más adelante.
¿Ya está siendo hecho? Ya, ya. Ya está. Entonces sería, por ejemplo, estaríamos hablando de poner... ... ... ... ... ... ... ... ... ... la propuesta del consignado es ese mismo componente y ahí yo detectar si es un consignado, el va a generar de un modo, si es de auto-acting, el va a generar de otro la única cosa que nos separó, son dos componentes distintas, first-law y reestructuración, eso nos separó
Porque el mundo de la reconstrucción es demasiado complejo para ponerlo junto a un postulante. Está bien, concordo. Ahí, Malú, vamos a tener que entender. cómo nos adaptamos, cómo traemos este componente para acá. Yo creo que hablando aquí de priorización, probablemente en Q3 no vamos a poder hacer eso, porque ahora está entrando el consignado con las garantías y tenemos muchas cosas para adaptar en esta parte de generación de precios de propuesta.
hasta mediados de julio. Después vamos a estar con el producto operando y intentando entender cómo va a funcionar este nuevo mundo de las garantías. Yo imagino aquí, Malou, no sé su opinión. de priorizar esto para el Q4. No podemos terminar el año sin estar en las nuevas plataformas. Creo que ese es el direccional. Pero traer un frame de priorización aquí es importante, pero no es urgente.
para ahora. Yo creo que es importante que lo hagamos. Tenemos que llegar a diciembre con Signano en las nuevas plataformas, pero no es urgente. Podemos programarnos y priorizar para Q4.
Creo que al final tendríamos que comenzar a hablar antes. Eso es muy difícil, no solo por las garantías, sino por todo lo que está sucediendo en el portafolio. Y al lado del portafolio ya... No es mucho esta conversación de las plataformas. Creo que tengo solo una última pregunta, Aurelia, no sé si esto ya fue pensado o discutido, pero aquí en Consignado hablamos bastante sobre la flexibilización de jornada para determinados públicos.
¿Cuál es la dolor? Hoy tenemos una jornada de contratación que es muy larga, muy extensa, y no es lo que vemos otros jugadores del mercado practicando. Cuando ella surgió, era la experiencia más corta de Acreditas. ¡Mentira! Puede ser de Acreditas, pero cuando miramos al universo de consignado en el mercado,
Nosotros todavía nos distorsionamos bastante. Entonces, hablamos mucho de cortes públicos, donde tendremos una jornada un poco más reducida. Entonces, no necesitamos hacer que el usuario pase por todos los estésis que él pase hoy. Esa cuestión de la flexibilidad, de poder elegir a este cliente, a Carol, si va a pasar por la documentoscopia o no en esta jornada. ¿Esto está contemplado dentro de alguna regla de componente? ¿Esto está a cargo de la B.U.? ¿Hay alguna discusión sobre esto?
La primera parte de Consignado tiene la parte de componentes visuales, que no estamos utilizando componentes, y tenemos la parte más fundacional, que es Consignado tiene un orquestador propio. No es un orquestador tan rápido como el alto fin, y hasta la estructura antigua de consignado, soporta un nivel de flexibilidad, pero no es el mismo nivel de flexibilidad que tenemos en la nueva estera. Entonces ese flujo estaría en la propia estera de la orquestación.
La propia orquestación va a ejecutar algunas políticas y con base en esas políticas va a determinar cuáles pasos van a estar disponibles para el cliente o no. Entonces, podríamos poner un paso de documento de copia, de biometría y demás para conseguir optimizar la experiencia, hasta crear experiencias diferentes para el cliente.
Sólo que esto está en un orquestador, ahí estamos hablando de un poco más de basquillo. Ese daría un poco más de trabajo para nosotros, y yo creo que tal vez este... y si necesitamos hacer un descubrimiento técnico para saber cómo colectamos bien la lógica torrentada.
Está bien. Hicimos esto hace poco, para poner la escopeta de documentos en algunas jornadas. Y nos dio un dolor de cabeza, porque nos dio un trabajo para recuperar el documento y todo eso. Algo que para el futuro tal vez valga la pena pensar en buenas prácticas para otras etapas. Pero bien, creo que quedó muy claro. Tengo una pregunta.
Hablaste del orquestador de Consignado, Aurelio. ¿Esto está previsto en algún equipo?
para crear este orquestador? Sí, tenemos un equipo dedicado al orquestador.
tiene un tiempo dedicado a eso, él cuida tanto de la propuesta...
como también el flujo de orquestación. Este equipo sería el responsable del orquestador y no conseguirá nada en el futuro. El consignado entra y puede hacer una inercia dentro del orquestador, pero la gobernanza va a estar con un equipo específico, todo este workflow, o sea, las demandas podrían ir directamente al equipo, no tendría que pasar por consignado por el equipo técnico.
El punto aquí es... Sólo que ahí estamos. Tenemos que tomar el consignado y centralizarlo en ese punto. Hoy el equipo está enfocado en auto-action. Ellos consiguen hacer el workflow de consignado. Pero el equipo de consignado va a tener que utilizar el orquestador.
Creo que tendremos que casar a los Roadmaps, por eso pregunté, estoy viendo a un equipo de orquestación muy enfocado en alto, no sabía si continuarían en alto y crearíamos un nuevo equipo para conseguir nada, pero estás diciendo que es el mismo equipo.
Tal vez tenemos que hablar sobre Roadmap. Y en qué momento ellos comienzan a mirar para Consignado también. Porque es justamente eso que Malú dijo, tenemos estas reglas en la experiencia de Consignado que son muy diferentes y necesitamos orquestarlo. a un paso que vamos colocando con Signalo en la nueva plataforma también.
Yo tengo que pegar lo que tengo hoy y colocarlo dentro de lo que yo tengo.
Entonces, el equipo de orquestador va a crear un workflow, va a crear un esfuerzo, pero el equipo de consignado todavía tiene que adaptar su base para poder escuchar al orquestador. Tiene que reagir a los eventos, a las alteraciones que el orquestador va a hacer.
La etapa del cliente próximo es la documentoscopia. y luego la interfaz tendrá que reaccionar y decir, ahora voy a mostrar una discopia porque el orquestador me mandó hacer eso. Entonces, esta parte está con un tipo de consignado, es decir, hay mucho trabajo de consignado para utilizar al orquestador.
El BPL, entonces, no sería ese orquestador, es algo mayor que el BPL. Sí, el BPL es... Si hacemos la migración correcta del... de consignada para el nuevo sector, el VPL prácticamente no va a tener utilidad. Sí, va a ser el AAP. Tipo, él va a dejar de existir. No diría que dejaría de existir porque necesitamos ejecutar algunas políticas, nosotros usamos otras aplicaciones para eso.
Pero yo diría que un 90% debería estar comprando plataformas y sólo un 10% de cosas muy puntuales, o sea, esto reduce drásticamente el escopo del equipo. Está bien, está bien. Creo que los próximos pasos, entonces, Carol, si puedes encontrar este material para enviar la planilla descentralizada de Tati, y luego yo comienzo a marcar ya las conversaciones con los PMs aquí.
de las plataformas y entender en qué piso están, y también necesitamos ver la cuestión del orquestador, si es por donde tenemos que empezar. Creo que debemos empezar por el orquestador. La interfaz, creo que si conseguimos... desacoplar la interfaz, usando el componente, perfecto, si conseguimos un tiempo para hacerlo. Pero el punto central es el orquestador. El orquestador es el que va a reducir la complejidad de vosotros en el día a día y traer la flexibilidad que necesitamos para testar perfiles y estrellas diferentes.
¿Qué sugeriría, Mariela? Necesitamos una visión clara de los workflows que tenemos hoy. ¿Cuáles son los workflows? ¿Cuáles son los perfiles que tenemos? ¿Cuáles son las etapas del cliente? ¿Qué ejecutan en cada etapa? ¿Políticas? Teniendo esa visión, podemos poner una idea con un tiempo de orquestación.
La táctica está enfrente del equipo de orquestación también, ¿no es así? Y luego, con la ayuda de alguien técnico, intentamos hacer un descubrimiento técnico para entender el tamaño del buraco. Intentamos entender el tamaño del esfuerzo que vamos a necesitar. Pero yo no intentaría aplicar un orquestador y ya intentar un nuevo fluxo enseguida.
Yo creo que tenemos que parar la migración por eso, porque tenemos que analizar la conversión y ver si no hay nada quebrando en medio del flujo. Si cambiamos algo del flujo en el camino, no sabemos ni qué quebró. Exacto. Malu, tenemos estos dibujos, pero creo que están espallados, ¿no? No tenemos un solo documento. No, habrá un poco en cada lugar. Y creo que también hay muchas cosas antiguas en la construcción del producto que nunca actualizamos. Entonces, necesitamos hacer una versión actualizada, porque de un año para acá...
Mundo Mestizo, Mundo Mestizo, Mestizo Pero creo que es importante traer a la regla los negocios juntos, no solo el técnico aquí.
Sí, pero ahí va a dar, por ejemplo, el comienzo para María comenzar, o sea, dentro del BPL va a estar allí, pide biometría, pide documentoscopia, ronda una política, espera política, ronda contrato, ya tiene un flow de acuerdo con la superficie. Claro.
Entonces, mi sugestión es, si no tenemos eso actualizado, Toma lo que está en el código, el código es la función de la verdad en este momento, y intenta transformarlo en un workflow, en un miro para comenzar. Y después, María viene complementando con las reglas, los negocios, etc. Sí, creo que es un buen comienzo.
Yo iba a decir que sería en el miro mismo, para que sea más visual. Vale, Malu, entonces vamos por partes, solo organizando aquí. Aurelio, cuando puedas, por favor, compártelo a Emilia con nosotros, de Tati, donde está centralizando los roadmaps. Con eso en manos, en paralelo, vamos a hacer pujar ese diseño. Yo creo que tienes que ir a conversar con los PMs con ese diseño en manos, ¿vale? Yo creo que antes de que tengas ese diseño para...
para conseguir tangibilizar el tamaño de la cosa. Con el diseño en manos, con la familia de Tati, empiezas a marcar los papos y empiezas a entender cuándo y cómo empezamos. Muy bien, pero muchas gracias por la explicación, personal, fue muy clara. De nada. De nada. Muchas gracias. De nada. De nada.
Pode deixar. A gente vai se falando. Até mais.

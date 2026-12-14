---
title: Actualización de Modernización de Arquitectura y Objetivos 2024 ‣
date: 2026-05-29
datetime_madrid: "2026-05-29 16:03"
datetime_brt: "2026-05-29 11:03"
source: notion-meeting-notes
notion_page_id: 36fed3be185b80e48f04c439226da063
notion_url: "https://app.notion.com/p/36fed3be185b80e48f04c439226da063"
series: MR-Programs
type: Comitê
language: ES
topics: [Arquitetura, AutoEquity, HomeEquity, Top-up & CCB-Mãe]
people: [Sergio Furio]
has_summary: true
has_transcript: true
transcript_words: 7096
raw: _raw/reunioes/2026-05-29_actualizacion-de-modernizacion-de-arquitectura-y-objetivos-2/notion-226da063.md
raw_id: reu-2026-05-29-actualizacion-de-modernizacion-de-arquit
---

# Actualización de Modernización de Arquitectura y Objetivos 2024 ‣

## Resumo

### Acciones Pendientes
- [ ] Migrar contratos de AUTO al sistema unificado la próxima semana
- [ ] Sergio coordinará reuniones sobre arquitectura de etapa de consideración y capa de conexión de canales
- [ ] Profundizar intercambio con equipo bancario sobre sinergias en reestructuración de contratos
- [ ] Compilar iniciativas de EndBank para sistematizar conexiones solicitadas por Ricardo
- [ ] Presentar monográfico sobre estrategia multicanal involucrando equipos de Growth y Canales
- [ ] Completar mapeo de funcionalidades de Recupera para determinar qué traer internamente
- [ ] Realizar sesión in-person detallada sobre experiencia de TopUp
- [ ] Sesión in-person (lunes) para revisar overlap entre componentes de plataforma y agentes de AI Factory Backoffice
- [ ] Alinear con equipo de MDM integración de catálogo de vehículos
- [ ] Ajustar reglas de comunicación para leads que abandonan jornada en Seguros
- [ ] Automatizar pago de débitos de vehículo en Q3 para TopUp
### Objetivos Anuales y Metas por Trimestre
- **Meta consolidada:** 90% de contratos nuevos reestructurados en nueva arquitectura al final del año, llegando a 74% general
- **AutoEquity:** 90% de contratos nuevos en nueva arquitectura al final del año
	- Q3: 30% de leads dirigidos a nueva plataforma
	- Q4: 90% de leads en nueva plataforma
- **HomeEquity:** 5% este año, comenzando ahora
	- Q2: 5% del volumen total de ventas
	- Q3-Q4: Escalar a 45% y luego 100%
- **Seguros:** 100% de nuevas contrataciones en nueva arquitectura
	- Q2: Estructurar trabajo necesario
	- Q3: Comenzar a escalar aprovechando componentes de AutoEquity
- **Consignado:** 90% usando componentes plataformizados nuevos
	- Q4: Traer orquestador para usar 90% de componentes nuevos
### Progreso de AutoEquity
- **Primera venta lograda:** Se completó primera venta pasando por nueva arquitectura después de fase de construcción intensiva desde marzo
- **Crecimiento esperado:** Aceleración significativa ahora que se estableció baseline, camino está más claro para iterar sobre casos no atendidos
- **Componentes entregados:**
	- Flujo de fallback para consultor cuando nueva jornada no puede atender lead
	- Reglas de comunicación transaccional
	- Portal de operaciones con modalidad de visualización
	- Componente de decisiones asistidas para Grey Zone
	- Integración de jornada de tarjeta de crédito
	- Estructura de datos de embudo para marketing
- **Conversión Perfil Oro:** Ajustes recientes en política de crédito y comunicación para mejorar conversión del flujo de fallback
- **Próximos componentes:** Asignatura de contrato, comprobación de dirección y renta
- **Expansión:** Nuevos perfiles dentro de AutoEquity con estructura CCB-MAM acordada
### Progreso de HomeEquity
- Comenzando estructuración en Q2 con meta de 5% del volumen
- Aprovechará componentes reutilizables desarrollados para AutoEquity
- Planeado escalar a 45% en Q3 y 100% en Q4 siguiendo principio similar a AutoEquity
### Progreso de Seguros
- **En producción desde 19 de mayo:** 1% de leads actualmente, planeando aumentar a 3% a principios de junio
- **Primer milestone completado:** Leadform con componentes de arquitectura, venta y portal de operaciones
- **Estabilidad:** 99% de estabilidad de nuevas aplicaciones (objetivo era 95%)
- **Ajustes pendientes:**
	- Componente complejo de traducción de catálogos de vehículos - necesita integración con MDM
	- Reglas de comunicación para leads que abandonan jornada
	- Mejora de conversión tras abandono
- **Próximos pasos:**
	- Actualización de póliza en app de Crosell
	- Comunicación vía WhatsApp para leads abandonados
	- Integración con nuevas aseguradoras
	- Posibilidad de editar cobertura
	- Integración de trabajo de IA de Seguros directamente en nueva jornada
### Implementación de TopUp
- **Público objetivo inicial:** CCBs en formato CCB-MAM, necesario para AutoEquity hasta final de junio
- **Timeline:** Entrega hasta mediados de julio considerando ajustes, luego migración de legado
- **Experiencia planificada:**
	1. Cliente ve oferta de top-up en app con simulación
	2. Resumen de propuesta con posibilidad de alteración
	3. Biometría y validación de datos
	4. Validación de datos bancarios
	5. Asignatura de contrato en pantalla
	6. Desembolso
- **Limitación temporal:** Detección automática de débitos de vehículo implementada, pero pago automático será manual hasta Q3
- **Nota:** Experiencia será revisada en detalle en sesión in-person tras provocaciones recientes del equipo de negocio
### Modernización de Collections
- **Unificación de sistemas completada:** Migración de contratos HOME al sistema de consignado ya realizada
- **Migración AUTO próxima semana:** Originalmente planificada esta semana, pospuesta por cierre de mes
- **Ganancias esperadas:**
	- Reducción de \~30% en tickets de Collections
	- Eliminación de problemas de sincronismo
	- Reducción de costos AWS y base de datos
- **Recupera - estrategia de reducción:**
	- Comenzar a extraer capacidades de Recupera este año
	- Ya se está extrayendo configuración de descuentos antes de onboarding
	- Mapeo completo de funcionalidades en progreso
	- Discovery continuo para determinar qué debe ser responsabilidad de Acreditas vs herramientas externas
	- Hipótesis: Discontinuar o adelgazar significativamente uso de herramientas como Recupera año próximo
- **Roadmap dinámico:** Ajustándose constantemente según avances de IA Factory
### Programa de Modernización de Riesgo
- **Incorporación reciente:** Programa de riesgo ahora parte de modernización de arquitectura
- **Enfoque fundacional:** Preparación para cambio de proveedores y mundo más agéntico en 2025
- **Decisiones y Políticas:**
	- **Situación actual:** Múltiples sistemas con misma responsabilidad (plataforma de decisión)
	- **Objetivo:** Centralizar en única plataforma de decisión que pueda trabajar con múltiples proveedores y motores
	- **Flexibilidad:** Capacidad de usar Krivo, otras herramientas de mercado, o motor de IA/agente
	- **Adaptadores:** Capa de traducción para estandarizar comunicación con diferentes motores
	- **Migración:** Garantizar que consumidores pasen por plataforma centralizada aunque inicialmente sigan usando Krivo
- **Colecta y Centralización de Datos:**
	- **Problema:** Redundancia de componentes accediendo a proveedores externos
	- **Solución:** Centralizar en sistema RDA existente
	- **Beneficio:** RDA tendrá acceso a datos externos, Krivo, otros motores y sistemas internos
	- **Resultado:** Remover redundancias y acelerar evoluciones arquitectónicas
- **Roadmap:** Alto nivel definido este mes, necesita detallarse en cronograma
### Preocupaciones Arquitectónicas y Multicanal
- **Cuestionamiento sobre multicanalidad:** Sergio planteó preocupación sobre si arquitectura está preparada para canales no lineales/caóticos como WhatsApp vs canales lineales tradicionales
- **Frontera entre conversación y core:** Distinción importante entre etapa de consideración (conversación caótica) vs formalización de propuesta (core) no está completamente pensada
- **Riesgo de paradigma de formulario:** Peligro de simplemente usar WhatsApp para rellenar formulario en lugar de repensar approach
- **Analogía corporativa:** Sergio mencionó proyecto Corp US 2007-2012 que fracasó por no anticipar cambio a móvil
- **Dos temas separados identificados:**
	1. Arquitectura en fase de consideración (conversación)
	2. Capa de conexión entre canales y backends/aplicativos - revisar coherencia con MSP y arquitectura de seguridad
- **Consenso vs velocidad:** Preocupación sobre buscar consenso con múltiples stakeholders en lugar de tomar decisiones rápidas
- **Necesidad de claridad conceptual:** Importancia de mapear misión de cada sistema y componentes antes de comenzar a escribir código
- **Arquitectura multicanal prevista:** Web, mobile, B2B, partnerships, WhatsApp todos contemplados en estructura
### Overlap entre Componentes de Plataforma y Agentes de IA
- **Superposición identificada:** Componentes de vistoria y comprobante de renta siendo desarrollados tanto en plataforma como en agentes de AI Factory Backoffice
- **Necesidad de alineación:** Definir línea que separa componente de plataforma vs agente realizando tareas
- **Sesión in-person planificada:** Dinámica de 4-5 horas el lunes para revisar en profundidad con iFactory, backoffice, modificaciones arquitectura, CA tools
- **Enfoque actual:** Concentración en experiencia web, cuidando que experiencia agéntica pueda conectarse o funcionar autónomamente
- **Conversaciones iniciando:** Discusión con AI Factory sobre expectativa de escala de agentes para integrar en jornada
- **Filosofía importante:** No es que agentes se "coman" componentes de plataforma ni viceversa, sino encontrar equilibrio
### Métricas de Salud del Negocio
- **Propuesta de monitoreo adicional:** Acompañar métricas de salud de negocio además de métricas técnicas
- **Ejemplos de métricas:** Ventas reales, conversión de clientes
- **Gateways de progreso:** Avanzar a próxima fase solo al garantizar X% de ventas y X% de resiliencia
### Coordinación con Banking
- **Conversaciones iniciadas:** Primera discusión con Margulis, Gabi y Tarsilio sobre conexión en sesión y funding
- **Proveedores externos:** Banco también tiene múltiples proveedores externos y dificultades
- **Próximos pasos:** Profundizar intercambios para identificar sinergias
- **Sistematización:** Ricardo solicitó compilar iniciativas EndBank en acompañamientos para sistematizar conexiones
### Contexto y Observaciones Generales
- **Fase de construcción completada:** Trabajo intensivo de construcción de componentes desde finales febrero/inicios marzo culminó en primera venta
- **Aceleración esperada:** Ahora es más iterar sobre casos no atendidos con camino más claro
- **Pesos atribuidos:** HomeEquity recibió peso de 2 por ser gran fuente de ingresos y pilar de compañía
- **Visión consolidada:** Evolución esperada avanzando hacia Q3 a lo largo del año
- **Sensación de timing:** Posible optimismo en segundo semestre vs mucho proceso de descubrimiento y definición en inicio de año
- **Confianza en secuencia:** Pese a incertidumbre, secuencia vista como coherente con planeamiento

## Transcrição

Las últimas no presentamos los números, los objetivos del año. Aquí están ya alineados y siendo comunicados. En resumen, el 90% de los nuevos contratos de AutoEquity hasta el final del año pasan por la nueva arquitectura. HomeEquity es el 5%, vamos a comenzar y hay un espacio para hablar más adelante en la presentación sobre eso.
Vamos a comenzar a hablar ahora en junio sobre HOMEACT. La originación es consignada 90, seguros 100% de las nuevas contrataciones en la nueva arquitectura. páginas 100% y los contratos en 90%. Los pesos fueron atribuidos, creo que la cambia que tuvimos allí fue un peso de 2...
para Home Equity, ya que vemos que es una de las grandes fuentes de recetas, es uno de los grandes pilares de la compañía. Y aquí, con la visión consolidada de cómo esperamos que esto evolucione, o que ya está evolucionando, estamos yendo al Q3. a lo largo del año. Voy a hablar brevemente de los tres dominios de auto, home y seguro.
En alto, no tenemos aún un porcentaje de contratos, tenemos un porcentaje de líderes que están dirigidos a la nueva plataforma y estamos... creciendo dentro de ese 1% cuánto de esas situaciones ya son interesadas por la nueva plataforma. Esperamos que E3 suba eso y también el número de leads que conseguimos...
atender por la nueva plataforma para 30% y en Q4 a meta de 90%. Este crecimiento es exponencial dado por la... por la cantidad de nuevos casos y que vamos a ser capaces de atender con los nuevos componentes y con el trabajo que está siendo hecho en el portal de operaciones.
Seguros, Home Equity, colocamos la meta en Q4, esperamos ahora en Q2. comenzar a estructurar el trabajo que necesitamos hacer y en Q3 debemos comenzar a verlo aprovechando una buena parte de lo que se ha desarrollado para AutoEquity. ya que son componentes reutilizables, y ahí ya comenzamos a crecer lo que puede ser atendido en el Q4.
Hicimos una presentación reciente sobre la manera en que pretendemos escalar y también seguimos más o menos el mismo principio, terminamos Q2 siendo capaces de atender y atender el 5% del volumen total de vendas y avanzar también de una manera muy parecida con AutoACT.
para 45 y 100%. Benalú, no sé si quieres comentar algo sobre eso. Es solo con signado, en realidad no es... a medida que no es volumen de contrato en la nueva arquitectura, que tenemos todos los contratos dentro de una nueva arquitectura desde el año pasado. Aquí es donde entendemos la diferencia entre nuevos componentes que...
Estratégicamente sería un buen ser usado en Consignado, que estamos haciendo en AutoAct, y evaluamos que hay un 20% que estamos construyendo para AutoAct. Podríamos hacer uso de Consignado, porque no estamos en ninguna versión anterior de alguna plataforma. Uno de ellos es el orquestador, así que nuestra meta es el Q4.
traer el orquestador para acá también, y con eso usar 90% de los componentes plataformizados nuevos como un todo. Nuestra meta es llegar al 90% de todos los contratos reestructurados al final del año, pasando por la nueva arquitectura. Aquí lo que queda de afuera es básicamente Home Equity este año, así que vamos a intentar avanzar al máximo de consignado, todo referente a Auto Equity y Home Equity para el año que viene.
Y hay una parte de Thiago, creo, del CMS aquí.
¿Tiago, algún comentario? Lo que falta aquí es consolidar estos números en un índice general que pretende crecer y llegar al 74%. Hasta el momento. Incluso, creo que podríamos terminar antes de lo que esperábamos. Así que estamos viendo si podemos hacer más cosas y afines con esta frontera.
Aquí sin muchos comentarios, seguimos tranquilos en relación a esta frente. Imagino que ustedes tienen la misma sensación, no sé si es que nosotros tuvimos mucho proceso de descubierta y de definición en el comienzo del año, que probablemente es normal.
o si estamos siendo optimistas en el segundo semestre. Y después otro comentario que ya haría, aquí hablamos mucho del producto, pero después hay toda una estructura. que no es del producto, pero que es relevante para caramba, como es por ejemplo canales, app versus web versus whatsapp.
etcétera, que no sé muy bien cómo se engancha aquí con eso. Bueno, sobre el crecimiento, creo que comenzamos a poner energía en la construcción y en la adaptación de los componentes. a mediados de marzo, finales de febrero, inicios de marzo, y creo que hubo una primera fase de mucha construcción de estos componentes.
que culminó, ahora vamos a hablar más en detalle sobre seguros y sobre AutoEquity, que culminó finalmente con la primera venda en AutoEquity, pasando por la nueva arquitectura. Así que, hasta llegar a este primer baseline, tuvimos toda una fase de construcción, y ahora es mucho más iterar sobre los casos que aún no podemos atender y ponerlos adentro.
El camino está mucho más claro ahora y hemos llegado a un punto en el que empezamos realmente a poder crecer con más velocidad. Esto explica un poco el hecho de que estamos comenzando a crecer solo ahora, y creo que trae un poco de seguridad. para esta afirmación de que vamos a crecer mucho más rápido. Sí, da un frío en la barriga, pero veo una secuencia que bastante...
coherente con lo que estamos planejando y lo que estamos viendo suceder. Masabicho, disculpe, solo hacer un punto muy rápido en relación a esto que hemos observado. Yo concuerdo con usted y necesitamos acompañar algunas métricas importantes, que son métricas, por ejemplo, de ventas.
Estamos volviendo a seguros, y no estoy diciendo que hay un error o que hay un problema, no es eso. Y por el momento no tuvimos ninguna venda. Entonces, en el mismo caso de la conversión del cliente oro, también vamos a llegar a esta... en la métrica saludable. Tal vez acompañemos, además de estas métricas que son muy importantes, también estas métricas de salud del negocio, que nos darán seguridad para poder escalar.
Creo que es un complemento a lo que estás diciendo. No, perfecto. Y en seguros comentamos un poco de eso. Fueron algunos gateways, algunas métricas que acompañamos. Solo avanzamos para la próxima fase si garantizamos un X% de vendas y un X% de resiliencia.
Estamos mirando para eso y deberíamos pincelar en el slide posterior.
Si no tenemos más comentarios o dudas, pasamos a la próxima. Había una pregunta sobre los canales. Sergio hizo una pregunta sobre los canales. Que... Dígale, Maça, después tengo un comentario también con relación a eso. Puedes comentar, puedes comentar.
No, yo quería decir, Sergio, creo que hay bastante discusión que hemos hecho sobre cómo adaptar, cómo va a ser el futuro del app, si va a haber app, si no va a haber app, cómo conectamos la conversación de WhatsApp, por ejemplo, en la jornada de segundos.
Marcos, ¿quieres que lo hablemos? En ningún escenario, en ninguna reunión, la gente dijo que no iba a irte a la piscina. Sí, perfecto. Si no va a irte a la piscina, en algún momento no vas a irte a la piscina. Puede ser que tengamos un momento contra la web, pero si la gente no ve ese mundo tampoco nos pidemos aquí que de repente vamos a tener una app que nadie quiera invertir.
Entonces tenemos estas discusiones sobre cómo plugamos WhatsApp, por ejemplo, en la jornada de seguros, cómo que nosotros... ¿Quieres hacer un comentario? No, eso es un comentario. Sí, eso es parte de nuestra estrategia de crecimiento. Necesitamos tener eso bien integrado.
Y el próximo paso de seguros, después podemos hablar un poco más, es justamente comenzar a hacer ahora esa etapa de consideración y customización, ser multicanal y principalmente apoyarse en WhatsApp, que demanda menos interfaz, ¿no? Está perfecto, pero solo quería hacer otro punto, que hay estas funciones con relación a los canales, pero lo que entiendo es que la arquitectura, imagina que hay la capa de arriba que son los canales, y lo que estamos hablando aquí es la capa de abajo.
que es el Loan Application, el orquestador, para usar el tema de Auto Equity en sí. Entonces, entiendo que la arquitectura que estamos desarrollando aquí se conecta a los canales. Por un lado tenemos los canales mismos, que ya estamos teniendo algunas conversas sobre el futuro de AAPI.
Inclusive aquí tenemos el proyecto de SMS que tiene que ver con crear su canal o website, etc. Y luego en otro extremo tenemos los aplicativos, los componentes dentro de la plataforma, etc. Entiendo que a pregunta de serio hay un poco, o que tenemos entre medio, es decir, esa arquitectura que conecta los canales con los sistemas, los aplicativos a través de las APIs.
que tiene esa camada de autenticación, monitoreamiento, que es transversal a todos, debería ser transversal a todos los canales, es un poco la pregunta, es una buena pregunta, ¿no? ¿O qué temos ahora mismo? ¿Acreditamos que es un modelo del futuro? ¿O que deberíamos hacer algún tipo de evolución o transformación en esa camada?
Bueno, yo creo que este cuestionamiento de Sergio no está tan claro aquí en esta presentación, Sergio. Por más que nosotros aquí, que estamos en el día a día, estemos cómodos de que lo que estamos construyendo va a conectarse a canales diferentes, yo creo que tal vez vale a gente de repente, en algún otro momento, traer eso para usted con un poco más de clareza, mostrando cómo es la arquitectura y cómo va a estar preparada para que podamos acoplar.
N diferentes canales en un futuro próximo.
web es un canal, mobile es un canal, b2b es otro canal, parcería es otro canal, todo esto está siendo previsto aquí dentro de esta estructura. Whatsapp es otro canal, podemos pluggear y así, más son, ya tenemos una estructura de multicanalidad aquí que está previsto en estas entregas.
Aurelio, el punto que me pongo es que en servicios financieros se habla de multicanalidad desde el mundo del mundo. No tanto, pero casi. En los últimos 30 años se ha hablado de multicanalidad. Y a multicanal y a servicios financieros normalmente no funciona bien. Y ya tienen fichos diferentes en cada lugar, más específicamente en el último in-person.
Comencé a percibir un tema un poco complejo que estábamos juntando con componentes core. que era el tema de cuándo corres cor y cuándo corres no corres. ¿Recuerdas? ¿Cuándo es so pappo versus cuándo es contrato? Pappo y contrato son dos mundos diferentes. ¿Contrato? Es cor para cacete.
Papo es papo. Podría ser papo de papo de cualquier cosa. Y donde se vota frontera es relevante. Cuando hay gente que habla de multicanalidad. Ahí un mundo viene un poco extraño, no? Porque cuando vos estás en un canal que es esencialmente un canal lineal. Overlap entre un canal lineal y un coro.
es bastante grande, como el lineal está listo para el coro. Cuando hablo de canales un poco menos lineales, más caóticos, no necesariamente hablo la misma lengua. No sé, me quedé con una sensación. en la conversación en persona, que eso no estaba, mi sensación puede ser, si ustedes están tranquilos, bien, pero que no estaba 100% pensado.
Ese trozo, y por eso quería que lo trajera de nuevo, porque tiene esa dor en la barriga. Sí, esa es la primera parte. Es caótico, es una conversación.
mandando un montón de datos, antes de que realmente comience una formalización de su propuesta. Realmente, eso ahí, no tenemos nada aquí todavía. Entonces, necesitamos llevar a cabo otra conversación. para que podamos hablar de la primera parte que mencionaste, Marcelino. La parte de consideración. Que necesitamos avanzar hasta la serie. No estamos considerando desde este proyecto.
Este es un clásico, cuando entramos en proyectos que son un poco fundacionales, estructurales y demás. En algún momento alguien aparece en la sala y cuestiona la parada entera y la gente puede ignorar. Hay muchas cosas que he ignorado y estoy feliz de la vida, calmo y demás.
Si yo tengo seis riscos, ignorar ese tipo de comentarios, ¿tá? Y ahí... Esto tendrá otra serie que da para preencher un formulario con un whatsapp y entonces eso básicamente es lo que hace perdurar el paradigma del formulario. como punto de entrada en el CORE. Y ahí, lo que hace WhatsApp es simplemente preencher el formulario. Ese es un aproach, y un approach que yo considero que no está bien pensado.
Si la gente cambia eso, por algún motivo que las discusiones de vosotros acaban de decir que tiene que ser un ataque de otro modo, esto cambia algunos de los componentes fundamentales. Por eso no quiero atrasar vuestros proyectos, porque ya veo que esto tiene una ayuda muy grande. No quiero poner más volatilidad, pero al mismo tiempo tampoco va a lo mejor.
La gente ve que un tren va para un lugar que va a descarrilar y la gente simplemente dice, bueno, aquí ya tomamos esa decisión y ya estamos aquí, ¿no? Nosotros estábamos planeando preparar un monográfico sobre este tema, ya involucrándonos en las áreas en las que se trata, porque hablamos muy poco con el equipo de adquisición, por ejemplo, Comunication,
y creo que hay una coordinación mayor que necesitamos hacer para poder presentar algo estructurado. Entonces, creo que ahora, para el siguiente paso, ya... Entendí, pero eso es lo que me preocupa, las corporaciones hablan exactamente la misma lengua que tú acabas de hablar, exactamente la misma lengua.
Tenemos 43 stakeholders que necesitamos input, coordinación, preparación, hasta llegar a un consenso. Entonces tenemos ese consenso que normalmente, cuando llega ese consenso, el mundo ya no es mundo y ya cambió el paradigma. Entonces ya empezamos a diseñar.
Y yo creo que es una locura, no puede ser que necesitemos ese consenso, ¡no puede ser! De verdad, voy a enviar a la turma de Growth y de Canaes para que podamos tomar las decisiones más rápidas. Porque mucho mejor. Masa, no estoy riendo, hombre. Es que realmente creo que estoy hablando.
No hace sentido buscar un consenso en cosas cortas, simplemente porque está teniendo una cosa que no estoy pensando. Así a gente no vota foto de lo que estamos falando. Es imposible ganar consenso cuando toma foto. No tengo un punto de partida. O qué estamos queriendo decir?
está pintado en algún lugar, si eso no queda pintado, el consenso va a ser infinito. Si puesto de reunión tras reunión tras reunión tras reunión. Pero segundo, vamos a ir con Playa a ver qué acontece con eso. Sabéis que es loco esto. La sonreacción, no estoy consiguiendo ver cómo en un proyecto tan relevante como este, tan grande, evitamos los problemas de acento.
Ricardo, Accenture corría el año 2007, se estaba diseñando la plataforma del Corp de Estados Unidos. ¿Cuándo se integró el proyecto? En 2012. En 2020, perdón, en 2010, se sabía que eso era una mierda de Corp. Era una mierda. ¿Por qué? Porque el mundo estaba cambiando y había un...
móvil. Toma por culo. Estás aquí en el medio del proyecto, te estás gastando 300 millones de dólares, ¿qué coño vas a hacer? Tira pa'lante. Y suelo que esto tendando a evitar que no se acontezca, que la gente identifique algunas cosas que no sonan bien, que dan un poco de dolor de estómago y que la gente ataque y las.
Está claro, está claro. He dicho que estamos hablando de dos cosas distintas, por eso estaba pensando. Una cosa es cómo garantimos que tenemos una buena arquitectura en esa fase, en esa etapa de consideración. que tenemos que hablar sobre eso o Timede Ingeniería como punto de partida. Es un tema que está pendiente, que conversamos in person, que aún tenemos que hablar.
Otra cosa que estaba pensando era más, que distinta, que esa camada de conexión de cualquiera de los canales, cualquiera de las etapas con los aplicativos de Backend que están en nuestra plataforma. Que en general está bien, como Aurelio ha dicho, está funcionando, está todo conectado, etc. No estoy prejuzgando, no sé cuál palabra en portugués.
No estoy pensando que está ruim, más yo me quedé pensando de si tenemos que hacer alguna evolución de eso. De facto ya estamos haciendo evolución, porque estamos incorporando conectores MSP, que es una nueva forma de conectar dentro de esa camada de multicanalidad con los sistemas. Inclusive arquitectura de seguranza do MSP que estamos desenvolviendo con la team de InfoSec.
Mi punto es dos cosas. Vamos a hablar de la etapa de consideración, vamos a garantizar que tenemos una visa arquitectónica cierta para eso, y segunda, vamos a revisar un poco esa cámara de conectar los canales con los backends si o que estemos evoluiendo más o que estamos creando un nuevo DMSP, más secure MSP, etcétera, todo tiene una coherencia arquitectónica también, que probablemente sí, más vamos a revisar también.
Yo tomo OLID para marcar reuniones sobre esos dos tópicos. Vale, entonces, ¿Malu? Hemos invertido un poco el orden, vamos a empezar con las modernizaciones en LAS. Puedes pasar, Massimo. Primero trajeron una actualización, trajimos este slide diciendo que teníamos dos programas de modernización en las, recientemente, muy recientemente en este mes.
Acabamos optando por también traer el programa de riesgo dentro de la modernización. Inicialmente, este programa estaba bastante voltado a nuevas capacidades para el negocio y demás. Y mirando hacia nuestro futuro, entendemos que hay cuestiones fundacionales que es importante que nos adecuemos a este año, pensando en toda la discusión de la cambiación de los proveedores, algunas cosas para un mundo más agéntico para el año que viene.
Y más adelante descubriré mejor sobre eso. Puede pasarlo así. Entonces, ¿no? Vamos a empezar a partir de ahora a tratar estos tres temas como modernización de la arquitectura en las. Un comentario muy rápido, Analu, ¿en ese trozo hay alguna cosa que tenga comunidades con las cosas que estábamos hablando con Bang?
Y la reestructuración de contratos y tal, que el banco también se atrapa al lado de ellos. A veces me preocupa que vea que hay complejidades de nuestro lado y complejidades de los dos y tenemos que lidiar con dos bichos al mismo tiempo, no se sienta quieto de lado, hay que estar en algún otro lugar para pegarle un poco de opinión.
Hablamos con Margulis recientemente, yo y Gabi, y tuvimos un primer discurso con Tarsilio, pero enfocado en algunas cosas en el sentido de nuestra conexión en la parte de la sesión, en la parte del funding en sí. Y también comenzamos a buscar y a entender de forma más profunda lo que tienen al lado de ellos, lo que tenemos aquí, y estas sinergias. Ellos tienen bastantes proveedores externos, también tienen algunas dificultades.
Pero lo que diría es que fue un chate inicial, Sergio, y ahora vamos a empezar a profundizar y hacer más estas intercambios para que podamos...
Es para entender, está claro. Déjame hacer un comentario rápido, Sergio. Ricardo nos pidió incorporar en los acompañamientos aquí todas las iniciativas de EndBank. Entonces, estamos haciendo un compilado de iniciativas de EndBank para que podamos sistematizar estas conexiones que hiciste ahora.
y como lazo.
Updates de la modernización de Collections. El primer paso era parar de tener tres sistemas diferentes, uno para el nuevo consignado, otro para el auto, otro para el home. haciendo la gestión de estos contratos de integración con Recupera. Esto ya no generaba un gran volumen de tickets, un problema de sincronismo, etc. Todavía no es cuestión de la plataforma de hecho.
Así que ya hicimos la migración de los contratos de HOME al mismo sistema que ya está consignado. Esta semana íbamos a hacer la migración de los contratos de AUTO, pero por una cuestión de cerramiento de mes. Hablamos de cooperación. vamos a hacer la semana que viene el tomamiento de los contratos de alta. En el próximo slide traigo un poco de ganancias esperadas con estas dos entregas. Tenemos algunas expectativas, inclusive, de reducción de OPEX.
También trajimos la discusión acerca de la recuperación. Teníamos todo un roadmap pensando en discutir las cosas de Recupera en el año que viene, pero empezamos a entender que algunas cosas de lo que ya estamos haciendo que va a hacer este año dentro de esta modernización, puede ser que algunas cosas ya podríamos empezar a pujar de dentro de Recupera para colocar en nuestros sistemas.
Así que no es que este año hagamos toda la modernización y descontinuemos Recupera. Aún entramos en lo que viene con Recupera. capacidades, tal vez dentro de este año ya comencemos a pujar. Por eso hay una línea de dominio, acuerdos y descontos que hemos pujado antes del onboarding de los contratos.
para ya traer ganancias ahora. Hoy en día, la configuración de los descuentos está dentro de Recupera. Esto nos está traciendo una dificultad, por ejemplo, en la fábrica de colecciones de EA, que necesita consumir esto. Dijimos, vamos a traer esto ahora, ya desbloqueamos algunas cuestiones en la AI Factory. Nuestro roadmap, obviamente, tenemos una visión a alto nivel de lo que va a suceder hasta el final del año, pero también estamos movilizando este roadmap constantemente para lo que está haciendo más sentido ahora.
hasta que los avances de la IA. Entonces, nos estamos desbravando mejor las cuestiones de Recupera, nos estamos preguntando mucho sobre cómo nos ponemos más inteligencia en las cosas, porque hoy, como está allí en Recupera... Hay una persona que entiende el perfil del cliente, hace la caracterización, o varias cosas que entendemos que podrían ser hechas de otra forma. Pero estamos dentro de lo esperado.
Perdona Ricardo, estoy aquí de un lado, no? Bueno, este negocio se recupera, la gente va hablando, va surgiendo, va voltando, se recupera aquella plataforma que desde un comienzo ya daba dolor de barriga. Y cuando normalmente no comenzó a dar dolor de barriga, acaba con vomitonas. Eso sería importante, separar dominios, entender cuál es la misión de cada cosa.
Recuperar es una herramienta de este tipo, de caracterización, si se recupera hay lógica de negocio adentro, si hay engines. si hay medios de pagamento, si hay conciliación. Hay cosas que son muy fundacionales de Acreditas que duvido, hasta el extremo, pensar que Recupera tiene que ser responsable de esto.
¡Haz sentido!
Sí, no, totalmente, yo concuerdo totalmente con eso. Yo pienso que, a mí me ha avisado que durante este año, este segundo semestre, tenemos que comenzar a testar esas ideas de qué parte de lo que es realmente inteligencia o operación o negocio, CORE, acréditas que está ahora mismo dentro de Recupera o dentro de Krivo o dentro de otras herramientas, podemos comenzar a sacar e incorporar en nuestros componentes de plataforma o en nuestros agentes de back office, etcétera.
y ir haciendo criterios sobre eso, cómo podemos ir adelgazando o tamaño la funcionalidad que estamos utilizando de esas herramientas. para, probablemente, a final de año, con ese criterio, hacer un plano para año que viene, tratar de discontinuar el uso y la dependencia de muchas de esas herramientas. Lo hecho a hipótesis que, probablemente, en año que viene...
podamos matar algunas de esas herramientas o al menos adelgazar moto, tal vez dejar un pequeño vacuo en algún caso, ¿no? Importante que estos próximos meses, esos casos que os he comentado, Nalu. podamos aprender, hasta de todas esas funcionalidades que comentó Sergio, cuáles podemos tener problema en traer a la gente, cuáles no, etcétera.
Sí, hace sentido y estamos haciendo este mapeamiento completo ahora de cosas de Recupera, por eso entró esta línea nueva, esta tercera línea aquí, de Discovery. que puede ser que mude un poco de nuestro roadmap para abajo, pero vamos actualizando. y que los caballos van al frente del coche y el coche va atrás y demás. Entonces hay cosas que son conversaciones un poco más conceptuales de para donde la gente camina.
y conversaciones que son más de mapeamiento, de descubrir detalles, que son más de cómo vamos a hacer. Y a veces yo fico un poco... un poco confuso con la misión de cada sistema que usamos, ¿sabes? Y eso es fundamental, ¿sabes? ¿Cómo funciona? ¿Cómo hago la cobranza? ¿Cuáles son los componentes de la cobranza?
Tienen algoritmos, reglas, presos, comisiones, parcelas, como un mundo medio que así. Y obviamente no todo está en recupera. Todo está en recupera como ejemplo, pero me gustaría que ustedes se cuestionasen si no tenemos aquí bichos. dentro de casa que tenga un perfil parecido. Entonces a veces está habiendo algo de contratos y en contratos no se acontece también, que de repente la lógica del contrato estaba dentro de la empresa que hacía asignatura, lo cual no tiene sentido, no hace sentido eso.
contrato, contrato, asignatura, asignatura. Aquí lo mismo. ¿Para qué estamos queriendo ese sistema? Porque después, ¿cómo llegamos hasta la implantación final? No tengo duda de que ustedes van a saber hacer, mapear, etcétera. Pero hay un paso previo y es que esto...
Estoy pidiendo para evitar que simplemente comiencemos a escribir código. Está aquí, CRM de cobranza, recupera una línea que comienza ahora, ¿sabes? Yo veo que para la descoberta no... Bueno, creo que aquí quedó la provocación. Estoy aquí disponible para debatir cosas de alto nivel.
para traer una visión a alto nivel de lo que estamos construyendo.
¿Puede pasar, Márcia, por favor? Entonces, con la caída de Romualdo, hemos previsto algunos ganancias. Esperamos una reducción de más o menos el 30% en la colección de Cataleón. Estos son los principales títulos que tenemos de problemas de sincronismo.
que acabamos teniendo por la cuestión de tener varios sistemas haciendo la misma cosa en general. Y una reducción de costo de AWS porque vamos a matar algunos sistemas y cuestión de banco también. ¿Puede pasar? El programa de riesgo, creo que solo para traer... Creo que hay mucha de esa provocación de mirar las cosas, los proveedores, y entender qué va a hacer sentido para nosotros el próximo año.
Entonces, ya habíamos mapeado y ya habíamos hecho algunas presentaciones sobre el hecho de que también estamos en riesgo, con múltiples sistemas, con la misma responsabilidad, etc. Vamos a traer a este año, dentro del programa de riesgo, un poco de este fundacional para simplificar esta arquitectura, para repensar cómo va a estar principalmente aquí la estructura de decisión.
y colecta de datos externos. No que la parte de precios y ofertas no esté evolucionando, hemos estado evolucionando con el tema del precio dinámico, etc., varias cosas, pero creo que la parte de políticas y decisiones y la colecta de datos externos...
Hay un fundamental técnico que necesitaremos cuidar con más cariño. Pasando... Edu, ¿quieres hablar un poco? ¿Edu también está aquí con nosotros? Bueno, en la parte de decisión, que es básicamente donde tenemos en los sistemas el flujo de análisis de decisión, motores de decisión,
Hoy en día todavía tenemos esta visión actual, así que consideremos la primera columna como sistemas consumidores de forma abstrata. El problema es que tenemos la segunda columna, entonces tenemos algunos sistemas que tienen la misma responsabilidad ser una plataforma para ejecutar políticas y motores de decisión. Y hoy trabajamos solamente con el crivo. Entonces existe un sistema para hacer esa conversión.
Y, de hecho, dentro del CRIB que hoy accede a algunos proveedores externos y también tiene reglas internas. En el siguiente slide queda claro para dónde queremos ir. que, de hecho, del lado izquierdo continuaremos teniendo varios consumidores y en la segunda columna tendremos una única plataforma para, de hecho, centralizar todos estos flujos políticas y flujos de decisión.
Y lo que cambia es que este único componente de plataforma tendrá la capacidad de trabajar con varios proveedores y varios motores de regla. Entonces, podemos seguir con Krivo, podemos trabajar con otras herramientas de mercado que son similares, o podemos construir un motor de decisión usando IA, usando algún agente.
y empezar a hacer esta experimentación. Puedo tener una parte de las políticas y decisiones con CRIVO, una parte con un agente, por eso es importante centralizarnos en un único componente de plataforma para que podamos hacer este chaveamiento y no ser un impeditivo de nuestra evolución de la ingeniería. Oye, Edu, no entendí bien el concepto de Adapter. ¿Dónde está la lógica?
del engine. Está a un lado de izquierda o a un lado de derecha? Me perdí un poco. A ver si consigo entender. La lógica de facto está en el engine, en el servicio. El adaptador es solamente una camada para poder adaptar los datos, como estos motores se vuelven para nuestra máquina interna. El Krivo tiene un contrato específico, si comenzáramos a trabajar con la Fycon tendríamos otro.
y incluso un agente de decisión puede tener un retorno específico. Entonces, la idea es solo padronizar para nuestra plataforma interna, pero estas dos cajas podrían ser una sola o podrían estar separadas, es más una cuestión de representación. Entendido. Ahora, ¿cómo funciona el proceso de migración de Asís al Tubi? Porque hoy, por ejemplo, esta caja que está en verde,
En el caso de la decisión de crédito, tenemos aquí un objeto externo que es el crédito. El crédito es hoy, si no estoy equivocado, quien toma la decisión de sí o no. Esa transición, ¿cómo se realiza? como dijiste, está centralizado en Krivo. Entonces, lo que necesitamos garantizar es que los consumidores pasen por la misma plataforma, incluso si seguimos en Krivo, porque el proveedor Starno sigue siendo él.
Así que es más garantizar que todos pasen por la caja verde para ejecutar la política Nucrivo que pasen por las otras. Porque si mañana configuramos para esta política, no quiero ir a Nucrivo, quiero ir a otro proveedor, Hoy es solo esta caja verde que tiene esta capacidad, las otras no van a tener. Entonces, es trabajar principalmente en esta segunda columna, para que no tengamos tantas redundancias.
Pero ahí, Sergio, tu punto sobre quién toma la decisión, hoy la decisión está en el CRI. Las políticas están configuradas allí. En el diseño del siguiente slide... ¿Puede pasar más, por favor? Las decisiones todavía están tomadas en las cajas de la derecha. O nuestro motor de decisión de IA, o el CRIV, o el motor de decisión API que colocamos allí.
Así que las políticas están configuradas allí. Tenemos una camada intermediaria, que es este adaptador, que es un traductor, básicamente, que conoce diferentes formatos de comunicación. y se adapta a todo esto, dentro de una camada interna que es el punto de contacto de todas las BIU, de todos los componentes que necesitan interagir con estas políticas y con estas tomas de decisión.
Bueno, dentro de este contexto de programa de riesgo, tenemos el desafío de trabajar con la colecta y centralización de datos. No necesitamos entrar en detalles de lo que es cada caja, pero queda claro que hay muchas cosas para centralizar los datos. Y de nuevo, la segunda columna, que es donde está la caja en verde, es donde tenemos herramientas internas con el objetivo de acceder a datos de fornecedores externos, mantener ese dato centralizado.
Y hoy, debido a motivos históricos y evoluciones, tenemos redundancias. Tenemos más de un componente que tiene esa misma responsabilidad. Entonces, eso trae algunos problemas. De la misma manera, si queremos evolucionar algo, hoy necesitamos hacer cambios en más de un lugar. Este es un problema. En el siguiente slide...
La idea es parecida con la parte de motor y análisis de decisión, es de hecho centralizar. Ya tenemos un sistema construido hace un tiempo, que es el RDA, que de hecho tiene este objetivo. de ser un centralizador. Entonces, en lugar de que los consumidores tengan que saber a dónde colecto un dato siendo sistemático el BOC, él puede solo se preocupar en preguntar al RDA.
y en el RDA este sistema de hecho tendrá acceso a datos externos, datos que fueron originados por CRIV, otro motor y sistemas internos. Entonces, es mucho este trabajo de remover redundancias, de tener algo centralizado, porque de hecho podemos para traer algunas evoluciones de arquitectura de una manera más rápida.
Este es un mapa de ruta muy alto nivel, como hemos dicho. Hemos decidido este mes seguir con esta frontera aquí y hemos hecho esta mudanza. Necesitamos detallar un poco dentro del cronograma, pero entonces tenemos aquí ahora esta segregación que dentro de este programa tiene enegler, eficiencia, originación, cosas más voltadas al negocio.
Y también vamos a seguir con el tema de modernización. Voy a pasar un poco rápido el próximo, para dar tiempo a Massa también para hablar. Porque acabamos hablando un poco de esto aquí en la agenda de CCB MAM, pero también para socializar con todo el mundo.
Habíamos hablado de que comenzaría por top-up y hemos hecho un recorte que es top-up para CCBs que vienen en formato CCB-muy. Entonces, para que podamos realizar la autoequidad, para que haya CCB mañana y hasta el final de junio, necesitamos tener un mecanismo de TOPAP que funcione.
para ese público en la seguencia. Así que eso es lo que vamos a enfocar hasta el final de junio. Nosotros lo dejamos hasta medio de julio porque sabemos que vamos a lidiar con algunas cuestiones, etc. Y después tenemos un trabajo que es la migración del legado, que es aprovechar el momento del top-up de AutoEquity.
para que un cliente que estaba en el arranjo de CCB actual migre para el formato de arranjo de CCB madre. Y después tenemos toda la parte de negociación que trajimos en alto nivel. si puede pasar la mazón, solo para traerlo, recordando un poco de dónde queremos llegar en términos de experiencia de esta contratación de Topap. Entonces, el cliente podrá entrar en el aplicativo.
ver una oferta de top-up, él va a poder brincar, disimular allí. Él ve un resumen de la propuesta, él también puede alterar allí, en ese momento del resumen de la propuesta, volver. Hacemos una biometría. Hacemos una validación de datos para ver si nada ha cambiado. Valida los datos bancarios que él ya tiene con nosotros, que eventualmente ha cambiado algo y él quiere alterar para dónde va a destinar.
Ese dinero ya asina el contrato en tela y seguimos con el desembolso. En esta primera entrega detectaremos automáticamente la cuestión de débitos de este vehículo. Hasta el final de junio no vamos a poder hacer el pagamento automático de este débito. Pero vamos a trabajar para eso también a lo largo del Q3, para que...
Inclusive, esta etapa que hoy es un paso manual, vamos a identificar, ya vamos a poner en el contrato todo correcto, pero va a haber un delay hasta el desembolso para que hagamos manualmente este pagamento. Esperamos en el comienzo de Q3 retirar... este flujo también y conseguir automatizar esta etapa, ¿sí? Pero, en general, existe aquí abajo, colocamos aquí, que reaprovechan todos los componentes que ya hemos estado hablando.
en la parte de la estructura también. Eso, un complemento muy rápido. Hemos hablado bastante de esta experiencia esta semana, inclusive con el equipo de negocio. Ya tuvimos algunas provocaciones de nosotros aquí, del equipo de negocios también, entonces ya hay una cosa u otra aquí que queremos evolucionar. Y entonces, Sergio, en la semana del In-Person, la idea es que pujamos una agenda para hablar sólo de esto aquí, sólo de esta experiencia.
mostrar cómo es que está, pasar detalladamente en cada una de estas paredes, para que todo el mundo esté aquí en la misma página. Sí, a mí me parece una locura, esta experiencia, a mí me parece una locura. Esto tiene un cliente que yo ya desembolsé y que él le tiene que pasar por seis telas para hacer un desembolse adicional. A mí es como... Entendía la lógica.
Pero si es la propuesta que estamos hablando, muestra la cara de nuevo, confirma los datos, confirma los otros datos, ahí demuestra que... Es por eso que hice este disclaimer, porque ya provocamos esto también. Sólo como nuestras conversaciones fueron muy recientes, volvimos aquí a la plancheta y en InPerson repasamos con usted.
comprobación de enderezo, renda y vistoría, de los resultados de este primer milestone de la jornada simplificada Perfil Oro. Hemos conseguido hacer esta primera venda y tenemos otro pendiente de asignatura de contrato ya sucediendo. A gente vio un pequeño ajuste que a gente necesita hacer para aumentar la conversión.
Disculpa, Autoequity. Autoequity, jornada de autoequity. Y los componentes que están en desarrollo ahora. Vimos que el flujo de fallback que implementamos hubo un resultado un poco menor que lo esperado del flujo actual. Hicimos ahora recientemente un ajuste en la política de crédito y con ajustes en la comunicación que también necesitamos hacer allí.
esperamos convertir esta conversión en compatible con la conversión actual en la nueva jornada. De facto, uno de los temas que vamos a tratar de revisar bien en in-person, en esa dinámica de cuatro o cinco horas, en la segunda, juntando ahí iFactory. de frontera y de factory back office, modificaciones de arquitectura, CA tools, etcétera, ¿no? Pero cuando estoy viendo o componente de vistoría o componente de renda…
desde el punto de vista del componente de la nueva plataforma. Al mismo tiempo, Otime de iFactory Backoffice, María Moreira de Otime, están creando o hay gente, para autofirmas o mismo, de pistoría o hay gente de comprobantes de renda, ¿no? Entonces, overlap, claro, ¿no? Entonces...
Vamos a resolver eso, vamos a revisar eso en profundidad en la segunda, no en personas. Ahora mismo, cual ha avisado de dónde la línea que separa o que es un componente de la plataforma, o que es una gente haciendo tareas.
Estamos enfocándonos mucho en la experiencia web dentro de este proyecto y teniendo cuidado de hacer que tanto esta experiencia agéntica pueda conectarse a ella, cuanto a funcionar de forma autónoma. Creo que ellos entran mucho más en la reducción de la necesidad de pasar el cliente por esta jornada aquí. Comenzamos a conversar con el equipo de AI Factory
para ver cuánto conseguimos y cuál es la expectativa de escala de ellos para comenzarmos a jugar dentro de esta jornada lo máximo posible para los propios agentes. Pero esta es una conversación que estamos comenzando ahora con ellos. Sí, es por eso. No necesitamos tener una respuesta. Tal vez lo único es remarcar de nuevo la importancia de esta conversación. Es un poco ese discurso de la muerte de los as, porque los hayentes se van a comer los as.
que no va a ser eso, ¿no? O mismo internamente, ¿no? Los ayuntamientos de De María se van a comer los componentes de la plataforma. Tampoco eso. Pero, en cierto modo, en parte sí, ¿no? Entonces, es muy importante que alineemos eso. en esas reuniones. Siguiendo, lo que nos entregamos, este flujo de fallback para el consultor cuando entendemos que la nueva jornada no es capaz de atender a aquel líder específico.
La regla de comunicación transnacional, que todavía está en el sistema de I.O.U., pero ya estamos mirando a Braze, a Segment y a todas esas otras... más modernas de comunicaciones. El portal de operaciones ya tiene modalidad de visualización y el componente de decisiones asistidas, que sería entregar una tarea de Grey Zone o futuramente algo que un agente no consiga resolver.
para que un humano pueda resolver. La jornada de cartón de crédito ya está integrada también en esta nueva esfera para ofrecer el cartón. Y la estructura de datos está en evolución de los datos de media y funil para el acompañamiento de marketing. Ese es el punto ahora. Para la próxima, ¿no?
mirando ahora estos componentes nuevos y las nuevas superficies, para tener estas nuevas superficies, la cintura de contrato, la comprobación de género de residencia. Sólo una observación rápida. Esto aquí casa exactamente con el monográfico de CCD-MAM que tuvimos.
que es la expansión de nuevos perfiles dentro de la esfera de Auto Equity, que es lo que el equipo está trabajando ahora. con toda la estructura de CCD-MAM acotada.
Perfecto, y sin preguntas voy a pasar para la insurancia. Sí, dos minutos, ¿sí? Sí. Insurreciente también hizo el primer milestone, entregue con Leadform todos los componentes de la arquitectura que soportan la venda y el portal de operaciones también en modalidad de lead on.
Tenemos algunos ajustes que necesitamos hacer. Tenemos un componente bastante complejo en Insurance, que traduce los catálogos de vehículos de las aseguradoras para un catálogo de créditos, para que podamos mostrar una... diferentes ofertas de diferentes seguradoras para el mismo vehículo. Y hoy todavía estamos usando un sistema antiguo de Acreditas.
La idea es terminar de alinear junto con el equipo de datos de MDM para que esto sea integrado en la plataforma de MDM y sea disponible como una información componentizada para... además de seguros para AutoEco, para las nuevas estrellas, y eso es algo que quedó pendiente y que estamos ajustando. Y la regla de comunicación y el disparo de mensajes del lead a lo largo de la jornada.
hasta el aumento de la conversión, porque en el caso del abandono de la jornada en el medio, vimos alguna oportunidad allí para... Estamos en producción desde el 19 de mayo, 1% de los leads hoy, estamos trabajando ahora para un aumento de 3% a principios de junio.
corrigiendo esta cuestión de la conversión. Y el objetivo de estabilidad de las nuevas aplicaciones, lo colocamos en 95%, pero estamos en 99%. Así que es una plataforma bastante estable y más simple de lo que teníamos. Ahora estamos trabajando en la actualización de la póliza en el app de Grozell.
comunicación a través de Whatsapp, de los leads que abandonaron Funil. las principales y la mayor parte de nuestro volumen. Ahora continuamos avanzando en las nuevas seguradoras y en la posibilidad de editar la cobertura. que es un punto de interacción mayor entre el cliente, él prueba y dice, no, no lo quiero. Y esto es muy ligado a aquel asunto que estábamos hablando de la consideración de...
y tener una conversación más simple para la persona seleccionar una cobertura más adecuada, esto a través del web y a través de la AI. Entonces, ya estamos haciendo el trabajo aquí de... ¿Cómo es que nos integramos el trabajo de IA de Seguros ya también en esta nueva jornada que estamos haciendo aquí directamente?
¿Va a pasar rápido aquí porque estamos con tiempo estorado? Está muy bien y tal. Si tiene alguna cosa urgente, manda un mensaje, por favor.

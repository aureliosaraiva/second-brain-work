---
title: "Entrevista Técnica: Marcelo Rezende - PagBank ‣"
date: 2026-05-13
datetime_madrid: "2026-05-13 15:03"
datetime_brt: "2026-05-13 10:03"
source: notion-meeting-notes
notion_page_id: 35fed3be185b80ef818af4506a8f4786
notion_url: "https://app.notion.com/p/35fed3be185b80ef818af4506a8f4786"
series: Avulsa
type: Entrevista
language: ES
topics: [People & Times, Arquitetura]
people: []
has_summary: true
has_transcript: true
transcript_words: 6378
raw: _raw/reunioes/2026-05-13_entrevista-tecnica-marcelo-rezende-pagbank/notion-6a8f4786.md
raw_id: reu-2026-05-13-entrevista-tecnica-marcelo-rezende-pagba
---

# Entrevista Técnica: Marcelo Rezende - PagBank ‣

## Resumo

### Acción Siguiente
- [ ] Marcelo tendrá conversación con Yago como próximo paso del proceso
### Presentaciones e Información de Contexto
- Aurelio Saraiva es Distinguished Engineer en Creditas, responsable de arquitectura de producto, patronización y optimización de ingeniería, vive en España hace más de 9 años
- Marcelo Rezende es de Minas Gerais, vive en São Paulo hace casi 8 años, su último trabajo fue en PagBank
- Marcelo trabajó 5 años en PagBank en gestión (coordinación y gerencia), enfocado en el producto de split de pagos
- Antes de PagBank, trabajó en empresa de consultoría de telecomunicaciones, desde desarrollador hasta tech lead, incluyendo coordinación de proyectos con clientes como Copel y OI
### Proyecto Split de Pagos en PagBank
#### Contexto del Proyecto
- PagBank tenía 4 sistemas legados de split de pagos en diferentes gestiones y directorías con estrategias distintas de evolución
- Los sistemas surgieron porque: el primer producto no atendió todas las necesidades del mercado, se crearon nuevos productos para clientes grandes, y dos soluciones vinieron de M&A (Amoeba y Ami)
- El objetivo era crear un nuevo producto competitivo con el mercado y absorber los 4 sistemas legados
#### Resultados Alcanzados
- Construyeron servicio competitivo con ADIN, Stripe, GetNet y Adyen en términos de features
- 3 de 4 sistemas legados ya fueron desligados, solo falta uno pendiente por migración de cliente (Votante)
- Economía total generada: R\$ 600.000 por mes al final del último gran deslizamiento
- API de Split tiene 100% de uptime en la página de status de PagBank
- Arquitectura resiliente - pasaron varios meses sin downtime causado por el producto mismo
#### Arquitectura y Stack Tecnológico
- Lenguaje: Kotlin
- Cloud: AWS con Kubernetes y Terraform (preparado para migración potencial a PageCloud)
- Arquitectura: Patrón Saga con dominios separados
- Mensajería: Kafka para eventos entre dominios
- Base de datos: Oracle y Cache, Redis para caché
- Cada dominio completa su parte del proceso y dispara eventos para los siguientes consumidores
- Sistema de alarmas para problemas en medio del proceso transaccional
#### Modelo de Arquitectura en Capas
- Construyeron arquitectura en capas para permitir diferentes formas de vender el split
- Split "in natura" como base, con capas superiores para: API de pedidos (para almacenar pedidos de clientes), API de recurrencia (para suscripciones)
- Arquitectura agnóstica - producto no necesitaba alterarse a medida que las capas superiores evolucionaban
- Integraciones con: motor de cobranza (cartón, boleto, PIX), servicios de movimentación financiera, agendamiento de recebibles
#### Estrategias de Cancelamiento
- Crearon estrategias de cancelamiento para atender mayor gama de clientes con pocas features
- Decisiones basadas en evaluación de comportamiento de clientes de sistemas legados
### Responsabilidades y Proceso de Trabajo
#### Nivel Estratégico y Táctico
- Actuaba en nivel de iniciativa (FL3) junto con POs, rompiendo en épicos
- Discutía arquitectura con especialistas
- Evaluaba estudios de negocio y viabilidad de alcanzar market share (trabajo conjunto con comercial)
- Hacía "double-check" de estrategia mirando con perspectiva técnica
- Buscaba que tecnología no fuera impedimento para mejor producto al usuario final
#### Interacción Cross-Funcional
- Producto era cross, requería interacción con varias áreas por ser crucial y no marginalizado
- Negociación con múltiples áreas para hacer entregas
- Coordinaba negociaciones cross-team para entregas completas
### Gestión de Stakeholders y Comunicación
#### Explicando Decisiones Técnicas
- Principal estrategia: buscar analogías y traducir impacto técnico a valor de negocio y cliente
- Ejemplos de negociación exitosa: actualización de versión de Java (mostrando riesgo de falta de soporte), implementación de Redis (reduciendo tiempo de respuesta y dependencia de sistemas externos)
- Conectaba mejoras de ingeniería con valor al cliente y ganancias de negocio
- También cuestionaba propuestas de ingeniería sin justificación de valor (evitar usar empresa como "playground")
#### Principales Desafíos con Producto
- Mayor atrito: negociaciones sobre tiempo de entrega
- Producto estudiaba objetos por largo tiempo (ejemplo: 1 año de estudio) pero esperaba desarrollo rápido (1 mes)
- Solución: generar acuerdos de entrega estilo Kanban, establecer requisitos de madurez de estudios antes de aceptar objetos
- Definía tiempos necesarios: 15-20 días para estudio de viabilidad y arquitectura, más de 1 semana para refinamiento con equipo
- Cada cambio de gestión/coordinación de producto requería repetir estas discusiones
### Visión sobre Inteligencia Artificial
- IA vino para quedarse como herramienta complementaria
- Estrategia: dar más responsabilidad gradualmente conforme modelos maduren, testeando y midiendo resultados
- Preocupación con costo (caso Uber mencionado) - necesidad de decisiones basadas en datos para evaluar qué tareas delegar
- Interés personal en spec driving development, usando en proyectos personales
#### Restricciones en PagBank
- Solo Git Copilot autorizado para autocomplete
- Computadores monitoreados, cualquier aplicación no homologada genera llamada de soporte en 10-15 minutos
- Chat GPT prohibido por miedo a liberar información crítica/confidencial/estratégica
- Tests con IA solo en pequeños equipos, no expandido a toda la empresa
- Posible estrategia futura: LLM interna con control total
### Proyectos que No Funcionaron
#### Integración PagBank con WhatsApp
- Proyecto entregado en plazo en 2022 para WhatsApp Pay
- PagBank quería posicionarse como uno de primeros jugadores (Cielo fue de los primeros)
- Perdieron ventana de tiempo de marzo por falla de comunicación del grupo de trabajo
- Próxima ventana solo en año siguiente
#### Feature de Cancelamiento Rechazada
- Desarrollaron cancelamiento rápido (1.5 meses) que afectaba solo al primario de transacción
- Tenían datos de clientes en legados que usaban este tipo de cancelamiento
- Gerente general de productos rechazó feature diciendo "nadie va a usar esto"
- Mandó quitar feature del sistema
- Dos meses después: Ultrafarma quería exactamente esta feature y traía receta expresiva, no vinieron por falta de feature
- Producto ya había evolucionado, tendrían que empezar de cero
#### Custodia de Dinero para Eventos
- Desarrollaron feature para empresas de eventos (custodia dinero de venta de tickets, solo libera en día del evento)
- Tenían clientes de ticketeras que necesitaban esta feature
- Solo pequeña cantidad de clientes vino a usar
### Preguntas sobre Creditas/Acredita
#### Validación de Arquitectura y Diseño
- Equipos tienen especialista para liderazgo de equipo, cerca de manager hay principal engineer
- Principal engineer mira estructuras mayores (unidad de negocio, conglomerado de tribus con sinergia)
- Aplicaciones nuevas/servicios nuevos pasan por evaluación de Aurelio antes de primera liberación a producción
- Evaluación incluye: estructura mínima necesaria, tecnología, arquitectura, si servicio es realmente necesario
- No hacen acompañamiento de features en producción, solo servicios nuevos
#### CI/CD y Política de Deploys
- Deploy continuo, no hay aprobación para producción
- Una vez hecho merge en pull request, pipeline corre y deploy ocurre automáticamente
- Pipeline CI/CD con Git-back, deploys vía Kubernetes (balanceo automático de pods y distribución de tráfico)
- Estimulado: cuanto más continuo, mejor
- Restricciones puntuales en algunas épocas del año por necesidad de negocio
- Mobile tiene release semanal por restricciones de tiendas de apps
#### Principales Desafíos de Ingeniería
- Mayor desafío: unificación y normalización tecnológica después de expansión rápida del negocio
- Reducir duplicidad de soluciones (contexto similar a PagBank con múltiples sistemas legados)
- Normalización de infraestructura y aplicaciones permitirá acelerar uso de IA
- Problema si cada aplicación trabaja de modo diferente: enseñar a IA 300 maneras de resolver mismo problema
### Información Adicional sobre Marcelo
- Desligado de PagBank en inicios de abril por layoff
- Se adapta fácilmente a equipos multidisciplinarios
- Asumía riesgo junto con el equipo desde estratégico hasta operacional, no solo codaba

## Transcrição

No, vamos allá, disculpa, yo estaba saliendo de mi habitación y salí volando de mi habitación. Hasta cambiar el contexto, sé que es difícil. Lo conozco bien, lo conozco bien. Si necesitas más de 2 o 3 minutos. Mi tiempo aquí es para responder tus preguntas.
No, bueno, no es una inquisición aquí, ¿verdad?
Bueno, yo me presento ahí, acá. Bueno, ahora yo...
¡Gracias por ver el video y por suscribirse al canal!
No sé si... No, no, creo que ya está. Bueno, y presentándonos de nuevo... Bueno, Aurelio. Actualmente yo... Yo vivo aquí en España. Soy de Florianópolis. No creo que sea hace un poco más de nueve años. No, bastante. hace un tiempo ya que en la empresa y actualmente yo estoy como Distinguished Engineer aquí en la academia. Entonces, hoy básicamente yo miro para toda la parte de la arquitectura, el producto de la empresa y la patronización y otras estructuras relacionadas a la optimización en términos de ingeniería.
Sí, bueno. ¿Puedo empezar? ¡Claro! Bien. Bueno, soy Marcelo, Marcelo Rezende. Brincadeiras aparte, no tiene nada que ver con el periodista. Siempre escucho esta... Yo soy natural de Minas Gerais, pero vivo en São Paulo desde hace casi ocho años, siete años y poco, casi ocho años.
Estoy viviendo en São Paulo, mi último trabajo fue dentro de PagBank, no sé si has oído hablar de PagBank. en el PagBank, que era un antiguo PagSeguro, después fue renombrado PagBank. Allí tuve una jornada de cinco años en gestión, tanto de coordinación como de gestión, un poco antes de ir al PagBank.
Trabajé en una empresa de consultoría, de telecomunicaciones, y fui desde desarrollador hasta tech lead, pasando por coordinación de proyectos y sustentación. Allí es donde tuve mucha oportunidad de trabajar en varias áreas. implementaciones de proyectos, llegué a trabajar en lidiar con sistemas legados, llegué a trabajar en la sustentación de clientes importantes.
Para citar a algunos de ellos, para darles un poco de contexto, ta, Aurelio, fueron entradas de proyectos, nuevos proyectos, manutenciones de proyectos de la Coppel. energía, pero más enfocado en la parte de Internet, por ser una empresa de telecomunicaciones allí. Entonces fue más enfocado en la parte de Internet de Coppel. Y por cuatro años y medio, yo trabajé en la parte de sustentación.
y en la parte de proyectos financieros de la OEI, la OEI Telecomunicaciones en Río de Janeiro. Después de eso fui al PagBank donde entré con un coordinador. Y después en la gestión. Mi historia dentro de PagBank fue siempre centrada en un producto único, que es el split de pagos que existe allí adentro.
No voy a entrar en los detalles ahora de esta presentación, pero si quieres aprofundir ahora, todo bien. Si quieres ir profundizando esto a lo largo de la entrevista, quédate a su gusto, como quieras conducir. Vamos a enfocar en la parte del Pac-Man que hay ahí, ¿no?
Si quieres hablar un poco más de tu día a día, de tu trabajo en el Pinebank, de tu proyecto... que usted trabajó allí también, de ingeniería. Voy a intentar pasar más SDLC para intentar ayudar, pero así, yo trabajaba mucho, nosotros teníamos un nivel de trabajo.
de FL3, entonces yo actuaba mucho en el nivel de iniciativa junto con los P.O.s, rompiendo esto en épicos, allí en la parte táctica. discutiendo arquitectura con los especialistas uno, y después bajaba para el equipo. Para el equipo, tenía todo el tech lead.
los desenvolvedores allí para actuar. Déjenme tomar una agua aquí, si no les importa.
Entonces, ahí, en la parte de operación, eso bajaba para el equipo, para el desarrollo. Mi fuerte, el mayor, era... tanto en la parte de iniciativas como en la parte estratégica y en la parte táctica del producto. siempre enfocado en el split payment.

El proyecto en sí es un divisor de pagos de la empresa y la idea era construir un nuevo proyecto y sustituir cuatro legados. allí dentro.
¿Este es el gumedume? No, no, no. ¿Tú lo notas? Sí, sí.
Entonces, hablábamos mucho allí, teníamos una proximidad con los productos, era un producto cross, teníamos interacción con varias otras áreas. por ser un producto no marginalizado dentro del ambiente. Era un producto crucial, necesitaba negociar con varias otras áreas para hacer las entregas y todo eso.
Entonces, yo miraba, ¿qué es lo que nosotros hacíamos? Un poco más en la práctica, ¿no? Yo tomaba las necesidades del producto con relación a la iniciativa. Yo evaluaba lo que ellos habían estudiado en términos de negocio, de posibilidad de alcanzamiento de market share.
Este era un trabajo conjunto con el comercial, así que hice toda esta evaluación como si fuera un double-check. Déjenme ver cómo está este estudio, qué es lo que hace sentido y lo que no. Vamos a decir, un trabajo en conjunto de Double Check, de la estrategia, y yo miraba eso con un ojo para el técnico, como voy a hacer...
Esa estrategia es casar con lo que ya hemos implementado en el nuevo producto, cómo voy a evolucionar el nuevo producto, permitiendo que el nuevo producto acepte nuevas evoluciones. en conjunto con el ecosistema que el PagBank ya tenía. Y aquí voy a traer algunos ejemplos más prácticos para ilustrarles. El Split en sí...
él acababa siendo un divisor de pagamentos que acababa accionando otros servicios de movimentación financiera, agendamiento de recebibles. Y tenía dependencia de servicios como cobranza de cartón, cobranza de boleto, la parte de captura de transacciones. Estoy hablando tanto de boleto, como de PIX, como de cartón de crédito.
Así que necesitábamos tener una comunicación muy grande con el motor de cobranza. ¿Y qué fuimos viendo a lo largo del tiempo? Una vez que entregamos este producto inicial de Split con esta cobranza, otros productos fueron utilizando. Y así se creó una estructura de camada, tanto para el negocio, que hacía sentido estructurarla,
una venda encamada. Por ejemplo, cuando digo una venda encamada, quiero vender el split de una forma un poco más seca. el Split más in natura, como él es. Entonces, ella tenía esa abordaje de venderlo in natura. No, quiero vender el Split con la posibilidad de almacenar los pedidos que fueron hechos por los clientes.
Entonces, había una camada por encima, que era la API de pedidos, que nos pasaba eso. Entonces, me gustaría poner el split dentro de la API de recurrencia, que es la API de asignaturas. Entonces había como si fuese una camada que iba creciendo. Entonces la camada de peticiones, perdón, la camada de asignatura, utilizaba la camada de peticiones para que la asignatura fuera un petición y tuviera ese registro, y evaluaciones de riesgo y tal, y todo más.
Y eso caía tanto para nosotros del Spit como para el motor de cobranza. Entonces conseguimos, en esta arquitectura de camadas, y creciendo todas las solicitaciones de pedido. Y esto se volvió natural hasta el punto de que, a medida que las camadas crecieron, nuestro producto no necesitaba ser alterado, sino ser totalmente agnóstico, a medida que estas evoluciones fueron sucediendo.
Además, teníamos post-transaccionales, que es la línea de cancelamiento. Creamos estrategias de cancelamiento de manera que atendiera a una mayor gama de clientes con pocas features. fue creando una serie de features y fue disminuyendo. ¿Cómo que tomamos esta decisión de hacer esto? Fuimos, de hecho, evaluando el comportamiento de los clientes, de los legados que ya teníamos.
No sé si es normal para ustedes, pero cuando entré en PugBank me causó una cierta extrañeza crearse un nuevo producto de Speed, siendo que ya tenían cuatro dentro. Dentro de una misma empresa, te causa una serie de extrañidades, y todos los productos... Duplicación de código, de reglas del negocio.
Demasiado. Te traigo el histórico de por qué esto sucedió. Entonces, eso me causó una cierta extrañeza. Dije, caramba, es un nuevo producto, pero ya tienes cuatro. Son cuatro productos separados, algunos de ellos estaban en gestiones y directorías distintas con estrategias distintas de evolución para el mismo producto.
Y entonces ellos dijeron, pues justamente esa es su extrañeza que queremos resolver. Entonces fueron productos que... Ellos crearon el primer producto. que no atendió todas las dores del mercado, vinieron algunos clientes grandes, pidieron un producto de Splittica que él no atendía y ellos crearon un nuevo. Pero esto lo que estoy diciendo...
Hace años, era un producto legado, dentro de Monolitho, etc. Entonces, ellos crearon este nuevo producto. Y después vinieron dos soluciones de splits provenientes de M&A, en las que ellos compraron dos empresas, Amoeba y Ami, que ya tenían sus productos de splits.
A lo largo de estos cinco años, la idea era crear un nuevo producto de Split que fuera competitivo con el mercado, que resolviera cuestiones que los competidores no podían resolver. y también absorber esos otros cuatro sistemas legados que teníamos. Voy a traer algunos números aquí.
Sí conseguimos construir un servicio de split concurriente al mercado, con muy buenas funciones, a punto de concurrir con ADIN, concurrir incluso con Stripe. Y luego se vuelven más cuestiones comerciales de convencimiento. Pero en cuestiones de features, estaba bien tranquilo para concurrir con Stripe, GetNet, Adyen, etc. Y los 4 sistemas legados también fueron aptos a migrar a todos los clientes.
De estos 4 legados, sólo uno está pendiente de ser desligado, porque su mayor cliente aún está en proceso de migración, que es el votante antiguo. Entonces, fue ese propósito de desligar los sistemas y eso sucedió. Esto generó una economía de equipos que estaban dando sustentación a estos cuatro legados y también una economía de infraestructura. Entonces, esta parte de lidiar con sistemas legados.
evoluciones, acompañar esa, vamos a decir, el finops de donde se puede ganar eficiencia operacional, ganar eficiencia financiera. de los proyectos, esa parte acabó siendo muy fuerte. El resultado que yo generé fue bastante intenso. El número que yo puedo traer aquí es al final del último.
del último gran deslizamiento, conseguimos totalizar una economía de R\$ 600.000 por mes allí adentro, que es una economía muy relevante cuando hablamos de un producto solo. Entonces, hablando un poco de estas entregas de los productos, acabé desestructurando un poco aquí mi línea de raciocinio, porque estaba hablando del SDLC y acabé hablando del proyecto.
No, pero yo lo acompañé. Puedes seguir. ¿Está dando para acompañar? Sí, sí. Bien. Si algo no queda claro, Aurelio, de verdad, por favor, puedes interrumpirme y dejarme preguntar. Perfecto. Así que intentaba casar mucho la parte de qué producto quiere y lo que desea como entrega, y yo colocaba algunos puntos así para no generar impeditivos técnicos.
en sus estudios, diseña como si la tecnología no fuera un impedimento para que ustedes tengan un mejor producto para el usuario final. Hagan un análisis como si la tecnología no fuera un problema, y ahí vamos a empezar a mirar lo que ustedes quieren, lo que de hecho es posible y lo que la tecnología no puede alcanzar, porque hay trade-offs de tecnologías que son usadas.
va a ser cuestión tecnológica, pero lo máximo que podamos alcanzar, vamos a buscar. Y así conseguimos construir una arquitectura extremadamente resiliente. Pasaron varios meses sin un incidente de downtime en nuestro producto, causado por nosotros. No me acuerdo, siendo muy transparente, no me recuerdo de downtime.
de nuestro producto, por él haber caído, pero por el downtime de dependencias de terceros, sí, sucedió, y nos fuimos mejorando sobre los temas, nos fuimos colectando feedback de por qué sucedió, y fuimos mejorando. Hoy en día, si buscas la página estatal de PagBank, la API de Split tiene un 100% de uptime. No que algunas aplicaciones o otras no sufran un tipo de problema, pero esto es totalmente transparente para el cliente.
Así que conseguimos construir una arquitectura que es confiable para el cliente y, además de la parte de escrow, el cliente puede ver casi en real-time su dinero siendo movilizado entre cuentas, prácticamente en real-time. Con una API simple y con una simplicidad de uso para el cliente, que fueron los principales requisitos.
¿Qué negocio trajeron para nosotros? Obviamente, los productos traen los requisitos y así se hace una negociación. Y negociaciones cross-team también para que toda la entrega sea hecha. Sí. Sí. Sí.
Pasando por tecnología, en lenguaje usamos Kotlin, en cloud usamos AWS, con Kubernetes, Terraform, para dejar el ambiente cada vez más estable. Y siempre sabíamos que había la posibilidad de salir de AWS y ir a una cloud interna de PageBank que se llama PageCloud.
Todo estaba siendo hecho siempre con Kubernetes y Terraform, para posibilitar eso. En cuanto a la arquitectura, hablando de transacción, Así que pasa por varias partes, teníamos algunos dominios, y una transacción que a veces parece simple, que es solo una cobranza, ¿verdad? Paso el cartón, yo recibo allí el...
veo la cobranza siendo hecha, recibo a veces una mensaje de mi banco diciendo que la cobranza fue hecha y ok, parece ser simple, pero no, hay una serie de procesos que ocurren detrás de eso y eso fue dividido en dominios, entonces se utilizó la estrategia de Saga
en que cada dominio era responsable de completar el proceso de esa transacción, ¿cierto? el disparar algún evento vía Kafka para el dominio siguiente, o para otros... él creaba, producía esa mensaje, para que N otros consumidores pudieran escuchar y disparar los procesos que necesitaban suceder. Si por acaso, en medio del camino, alguno de estos consumidores no lo lograra, de ahí para adelante...
comenzaban a generarse alarmas para que aquellas personas pudieran resolver el problema lo más rápido posible y que la transacción estuviera constante lo más rápido posible hasta el final de todo el proceso. Entonces siempre hubo esta cuestión en el proceso Saga de que yo cuido aquí de mi dominio y garantizo mi parte, disparo mi evento de Completed para quien va a oír mi tópico, para que estas personas puedan hacer, para que estos dominios puedan hacer lo que necesita ser hecho y que ellos garantizan.
y que todo el proceso salga como si fuera una transacción única, ¿no es así? En términos de tecnología, hablé de arquitectura, hablé de lenguaje, hablé del Kafka. arquitectura baseada en eventos en Saga, banco de dados, usábamos Oracle y Cache, usábamos Redis a ver si no me está faltando, si no me está faltando memoria más ningún, Docker obviamente, usando Kubernetes, Docker viene junto
Déjame ver si no me está faltando una memoria más, cara. Más de ninguna.
Aurelio, si me falta memoria más una, pido perdón, pero no...
Una otra duda, en el día a día, construirse descubrimientos de ingeniería... a veces es un poco complejo, especialmente si no tienes que resolver redundancia, resolver cosas de ingeniería en sí muchas veces el negocio no entiende y el producto también menos aún ¿Cómo lidabas con estas situaciones en el día a día?
para poder lidiar con los stakeholders encima de esta necesidad, aunque todo el mundo vea que hay dinero flotando en todos lados, pero al mismo tiempo, ¿está funcionando? ¿Por qué me voy a interferir en esto? Sí, voy a decirte que mis grandes dificultades, solo para aclarar esta pregunta,
¿Explicas las cuestiones técnicas para los P.O.s, por ejemplo, para el personal de negocio, para que entiendan por qué eso debe ser hecho? En conclusión, mi gran problema con los productos nunca fue explicar estas cosas, porque siempre buscaba buscar analogías, algo más palpable para ellos.
Y muchas veces mirando y diciendo que necesito mejorar, por ejemplo, necesito subir la versión de Java de mi aplicación ¿Para qué? Porque voy a perder el apoyo de Java en X tiempo, en X tiempos. ¿Pero eso impacta en qué? Impacta que si tengo un problema, no tendré a nadie para recorrer, no tendré a la empresa detectora de Java para ayudarme.
¿Entendido? A resolver el problema. Entonces ellos miran y dicen, pues no, pero eso es difícil, ¿por qué? Porque ellos habían tenido una experiencia anterior con la Oracle, en la que tuvimos un problema con el banco de datos de Oracle allí. Y ahora que demoró para atender. Le dije, cariño, sólo demoró. Imagínate si el tipo no está dando manutención. Ellos, no, no, entonces vamos a actualizar.
Comprar espacios allí en el roadmap de tecnología con ellos para tener estas mudanzas, ¿no? Cuando hablábamos, caro, necesito poner un Redis, necesito ganar un tiempo para poner un Redis aquí. Siempre intento mostrarles cuál es el gano, qué negocio van a tener y hasta con el cliente. ¿Recuerdan el tiempo que tomamos para responder? Entonces traía datos. Tomamos tanto tiempo para responder.
para el cliente aquí, da información respecto a su taxa. O, cuando sucede en el sistema XPTO-KI, nos quedamos fuera del aire por consecuencia. Pero si yo pongo un Redis aquí, porque son informaciones que cambian con poca frecuencia, si yo pongo un Redis aquí en el Roadmap, este tipo de problema no sucede más, no estoy impactando al cliente.
Siempre intento buscar, intentar conectar lo que ingeniería quiere hacer con algo de negocio. No simplemente no voy a mover si está funcionando, no lo muevo. Tengo que mostrar ese gano y valor al cliente. Y también hay el lado de pesarse esas cosas como, ah, vamos a usar el banco porque es legal, y eso puede venir del lado de la ingeniería. Este tipo de cosas también ayudan mucho cuando yo empiezo a cuestionar, ok, pero gente, ¿ustedes quieren usar este banco?
¿Por qué? ¿Ustedes quieren hacer estas mudanzas? ¿Por qué? Y así, Aurelio, no sé si usted ya pasó por este escenario, pero yo ya llegué a pasar, por ejemplo. Un hombre que estudió una arquitectura XPTO y pensó que era una arquitectura increíble. Y de repente el hombre propone cambiar la arquitectura entera del sistema.
¿Por qué? Porque él quiere ponerlo en la práctica. Quiere usar la empresa como playground. Exactamente. Entonces, este tipo de situación... Es donde digo, no puedo justificar esto con negocio, pero principalmente no veo el ganancio en lo que me traes, así que acaba siendo un convencimiento de ambos lados, ¿sabes?
resulta ser un convencimiento tanto del ingeniero o del tech-lead que, como dijiste, esta expresión nunca la había oído, que es usar a la empresa como playground, no la había oído. Pero es donde el hombre quiere hacer su prueba de aprendizaje dentro de la empresa. Dice, si quieres aprender esta tecnología, ¿por qué no haces un case en tu casa, un case más complejo?
¿Entiendes? Pero para acá no es necesario, vas a venir con un cañón para matar a una antoja, no hay necesidad, la arquitectura que tenemos es robusta. Está aprobado que es robusta. Vamos a enfocar en lo más importante. Entonces, hay estos dos lados de negociación que acabamos viviendo. Cuando puedo extraer de la persona...
Esas mejorías hacen que sea más fácil negociar con el producto, porque se traduce en ganos para el cliente. con foco en el cliente, así se puede traducir un poco mejor. No voy a mentir que mis grandes problemas con el producto, y creo que esto debe ser de gran parte de las empresas,
Las discusiones siempre fueron sobre el tiempo, el tiempo de entrega, porque muchas veces se quedan mucho tiempo estudiando algo. Voy a usar un ejemplo, ya hubo objetos que quedaron un año en sus manos siendo estudiados. y de repente, estaban siendo estudiados, y de repente querían que la ingeniería se entregase en un mes. Y yo dije, caray, la proporción no cabe. Si llevas un año para estudiar esto, ¿cómo voy a desarrollarlo en un mes? Esa proporción no cabe.
Entendido? Y ahí fue donde comencé a generar acuerdos y negociaciones con ellos. Y ahí entra mucho en la línea ágil de generar acuerdos, en la parte del cambán, generar acuerdos de entrega, de que ellos tengan los entregables. tener una lista de objetos para nosotros y solo aceptar eso a partir del momento en el que un cierto listón de maturidad de su estudio esté completo.
Y yo decía, necesito X tiempo, 15, 20 días para hacer un estudio de viabilidad, una construcción de arquitectura, necesito más de una semana aquí para la discusión y el refinamiento con el equipo. Esos son los tiempos que necesito. Entonces, si toman más tiempo en eso,
No significa que yo voy a llevar menos tiempo adelante, significa que ustedes están postergando la fecha de entrega. Y eso lo estoy explicando. Y esa parte es donde yo tenía más dificultad, donde los asuntos escalaban. ¿Entendió? Todo el tiempo que se cambiaba la gestión, la coordinación del producto, yo tenía que volver a esta misma discusión.
Siempre, siempre, siempre. Pero después de un tiempo, si las personas se mantenían, ellas entendían, y así podíamos tener una cadencia mejor. Porque ellas miraban y decían, no, necesito prepararme, porque el tipo va a necesitar tanto tiempo allí para...
para se entregar, para entregar, entonces eso acababa siendo uno de mis mayores atritos allí con el producto.
Bien. Mi visión. Voy a separar la empresa de mi visión, porque tenemos visiones distintas aquí. Para mí, IA vino para quedarse. Es innegable. Es una herramienta complementaria que vino para quedarse. En mi opinión, no hay mucho que discutir. Yo creo que el punto es entendernos donde aplicarla con seguridad y dar más responsabilidad al IA cuando sea necesario.
confiando, conforme los promedios que le entregamos se vuelvan más maduros, le daremos más responsabilidad para poder hacer algunas cosas allí adentro. Así que vamos testando, viendo cómo evoluciona, viendo los resultados, midiendo, dando cierto, más responsabilidad, dando cierto, más responsabilidad.
Hay un asunto que se ha discutido en las últimas semanas, el caso del Uber, que es el asunto del costo. En este asunto, ¿qué es lo que yo pienso? Si la cosa está en esa línea del curso, entonces tal vez no solo delegar responsabilidad, sino saber cuáles tareas delegar para que no quede más caro que los desarrolladores que estaban allí adentro.
que estaban allí adentro, y eso van a ser decisiones muy basadas en datos y medidas. A veces puedes contraponer los resultados de un equipo contra el otro allí, y intentar ir viendo, o haz un test usando IA, un test sin usando IA, y viendo estas cuestiones de costo, para que no salga más caro que los desarrolladores que estaban allí, creo que es así. Ese acaba siendo mi punto de vista.
Lo que he estado leyendo y percibiendo allí es la parte del... ...spec... ...nuestra, no me ha salido el nombre... ...spec driving development. Spec driving development. en el que se describe todo correctamente lo que se necesita idear, da su contexto, coloca los límites hasta donde puede trabajar, hasta donde puede moverse, avalía su plan y...
y luego dispara y revisa el resultado. En este aspecto, en mi parte, voy a ser totalmente transparente, no tuve la oportunidad de usar esto dentro de la empresa. Estoy empezando a usar esto en proyectos personales, después te voy a explicar lo que no tuve la oportunidad de usar dentro de la empresa, por dos grandes motivos allí. Dentro de la empresa, la IA fue muy adoptada inicialmente solo con GitPilot en la parte de autocomplete.
Ellos tienen una restricción muy grande en cualquier IA, entonces no podemos usar IA que no sea dentro de la empresa, no se puede. Usa IA que no sea homologado o autorizado, entonces tu computador siempre está siendo monitoreado. Cualquier aplicativo que usted instale allí adentro, que no sea de autorización de la empresa, en 10, 15 minutos alguien de soporte te llama.
Entonces no tienes esa total libertad, y los tests con IA están siendo hechos en algunas pequeñas equipas. En las equipas que yo he trabajado, solo fue el Git Copilot. Así que era más para autocomplir, pero no para la ejecución de tareas enteras. Así que la experiencia que tengo acaba siendo más curiosidad de trabajar en casa. Esa es una parte que tengo mucha curiosidad de desarrollar. Porque, como dije, es una tecnología que viene y está viendo para quedarse. Muy fuerte.
Y tengo mucha curiosidad de desarrollarla. Y con respecto a la empresa, no sé si ellos están... Están avanzando más con relación a eso a otros times, yo chutaría que no, porque yo fui desligado en comienzos de abril por el layoff que el PagBank viene teniendo.
Así que yo no sé, desde abril hasta ahora, si esto se ha expandido, pero por la velocidad de la empresa, yo creo que todavía se está expandiendo en otros proyectos. Algunos pequeños proyectos no deberían haber llegado a la área en la que yo estaba. No llegaron ni a usarla en la área de operación, negocio...
Nada, nada. Todo el mundo lo resolvió por su propia cuenta. Para que tengas una idea, el chat GPT era prohibido. Preguntar para el chat GPT era prohibido, usando el computador de la empresa. ¿Entendió? ¿Por qué? Porque ellos tienen un gran miedo de hacer preguntas y liberar información crítica de la empresa en las preguntas.
informaciones confidenciales, informaciones estratégicas. Entonces, ellos dijeron que ni preguntas al chat de GPT se podrían hacer. Entonces, llegamos a ese punto de control de IA. Lo que yo creo que ellos van a hacer es llevar una LLM interna y tener todo el control de lo que está siendo cuestionado y cómo entrenarla.
En ese punto, ellos están muy reticentes, ¿sabes?
Exactamente, exactamente, pero así como te dije, no es falta de interés mío, pero yo solo puedo ir hasta donde la empresa me permite. Allí yo tenía ese punto, si yo instalaba un chat en GPT, una vez instalé Brave en la empresa y en 15 minutos ya tenía a alguien me ligando.
El browser no era homologado, no podía ser utilizado, porque el browser que tenía en la máquina paró de funcionar y yo no estaba consiguiendo trabajar.
Complicado, sí. No, bueno. Pero... Voy a volver allí. En cinco años estaré en Depagmic, ¿vale? ¿Qué proyectos han ido mal? ¿Qué proyectos han ido mal para su control y cómo se gerencian? ¿Puede ser Splitter o Macro, puede ser de Cine? Porque proyecto, proyecto... No, me acuerdo de un proyecto. Porque en proyecto hablábamos de Splitter.
pero un proyecto que dio mal que yo participé fue la integración de PagBank en Whatsapp. ¿Por qué le dio mal? Nosotros entregamos el plazo para integrarse al PagBank, al Whatsapp, con medio de pagamento, fue en el 2022. donde el Whatsapp iba a comenzar a tener un Whatsapp Pay, y el PagBank quería posicionarse como uno de los primeros jugadores a estar dentro del Whatsapp Pay. Recuerdo que Cielo fue una de las primeras a entrar allí.
Así que terminamos el proyecto dentro de eso. Y en una falla de comunicación de todo el grupo de... O sea, el grupo de guerra de trabajo para hacer que eso sucediera, perdió su tiempo de marzo. Y la ventana era solo en el otro año, ¿entiendes? Entonces, este yo considero un proyecto que dio mal, a pesar de...
A pesar de todo esfuerzo, a pesar de todo haber sido entregue en el plazo, faltó clareza en la información y perdimos este proyecto. Y se perdió por problemas de comunicación con el equipo de Whatsapp. Otro proyecto que no funcionó. Me confieso que me quedé muy frustrado, porque mientras estábamos evolucionando el producto de Split,
La parte transaccional funcionaba muy bien, pero no estaba lista para recibir clientes porque necesitaba una ficha importante para recibir cancelamiento. Entregando el cancelamiento, ya podríamos ir al mar abierto. Empezamos a mirar el mercado y vimos que si hiciéramos un cancelamiento
que era un cancelamiento extremadamente rápido de hacer totalmente dentro de nuestra equipa. Nosotros conseguimos hacerlo rápido, entregarlo rápido para aquel tiempo era una cosa de un mes y medio, con todas las burocracias de la empresa. un mes y medio allí para se entregar, ir al mar abierto, pasar por el área de seguridad, el área de riesgo, colectar todas las aprobaciones para ir al mar abierto. Terminamos el proyecto, llegó la hora de las aprobaciones.
El gerente general de productos miró el producto y dijo, hombre, nadie va a usar esto aquí. Y teníamos datos que comprobaban que había clientes que lo usaban. Él dijo, no, nadie va a usar. Era un cancelamiento que afectaba solo al primario de la transacción. El primario de la transacción sería el gran responsable. Y en una división de pagamento debe afectar a todo el mundo.
Pero nosotros dijimos, tenemos clientes hoy dentro de los legados que trabajan de esta manera. Podríamos al menos tratar de traer a estos caras, y listamos. No eran grandes TPVs, pero yo dije que al menos podíamos traer a estos caras ya para dentro, ya comenzó a disminuir un primer paso hasta que evolucionamos para la segunda feature.
El tipo no quiso, no quiso, no quiso, mandó a quitar esa feature del sistema, esa fue una discusión, una negociación con un producto que no conseguí vencer. Nosotros lo retiramos. Dos meses después tuvimos una reunión con Ultrafarma y Ultrafarma quería exactamente este tipo de cancelamiento y iba a traer una receta muy expresiva.
allí para dentro del producto. Y ellos no vinieron por falta de esta feature.
Este es un proyecto fallo por el impacto financiero, por la oportunidad de costo. Era un proyecto pequeño, pero después de dos meses el producto ya había evolucionado, tendríamos que empezar de cero de nuevo para hacer eso, y ellos ya habían perdido tiempo de negociación con otra firma.
Así que es uno que también miré y pensé, no, aquí hemos fallado. Otro que puedo considerar que hemos fallado fue este estudio de custodia, en el que custodia es hacer la venta. de un, de un, de un, funciona mucho para empresas de eventos. Ella hace la venta del evento, solo que ella solo va a recibir el dinero de hecho en la venta de los tickets.
Entonces, ella custodia ese dinero y libera, conforme el dinero de los títulos va viniendo, ella solo libera ese dinero para quien está involucrado en el evento. Entonces, hay gente de marketing, gente que monta toda la estructura del evento. Ella libera ese dinero solo en el día del evento.
Ellos reciben ese dinero antes, pero solo lo liberan en el día del evento, así que tendrían ese custodio para nosotros. En la presentación hablaba mucho sentido y ya teníamos algunos clientes. dentro de la empresa de etiqueteras que necesitaban esta feature allí. Nosotros construimos, mostramos, entregamos y solo una pequeña cantidad de clientes vino. Entonces, yo considero...
Una falla también. Puedes ver que las fallas que pongo no son solo fallas de ingeniería como entrega, son fallas en general, fallas de productos. Exacto, una fase de proyecto, porque como yo me veía trabajando desde la parte estratégica hasta la parte operacional, yo solo no codaba, yo me colocaba junto, asumiendo un riesgo como todo el mundo.
Así que sí, es otro que considero una falla.

Yo quería dejar los últimos minutos que tenemos aquí para invertir aquí, para preguntar lo que quieras sobre Greditor, y cuando pueda responder, respondo para ti también, en términos de estructura, teams, procesos y demás. Perfecto. Sobre el tema de los equipos, tengo curiosidad, porque en este punto soy muy
Me adapto muy fácilmente a trabajar con equipos multidisciplinarios, si tiene que ser A, no tiene que ser A, si tiene que ser M, no tiene que ser M, esto para mí es muy tranquilo allí. Pero mi curiosidad mayor es cuando entramos en el nivel táctico y en el nivel estratégico, ¿no? ¿Cómo funciona...
Esa parte de diseño, vamos a decirlo así, de diseño de solución. ¿Cómo que esa responsabilidad o validaciones de double checks, ellas funcionan? Dentro de Acreditas, voy a usar un ejemplo de lo que yo había hecho en mi trabajo. Usaba el Teclid, yo y a veces un especialista, nos dibujábamos la arquitectura.
Pero siempre es bueno tener la visión de otras personas, incluso más séniores que nosotros. ¿Existe este tipo de validación dentro de Acreditas? No sé si ustedes tienen un cartel especialista, pero serían Staff Engineer 1, Staff Engineer 2, 3 y 4. ¿Es accesible hablar con ellos para que validen? ¿Esto es esperado principalmente?
Es esperado así, porque básicamente los equipos tienen un especialismo.
para la liderazgo de varias escuelas en sí y y y muy cerca de un manager hay un príncipe ingeniero también Generalmente el príncipe está mirando a estructuras mayores, como por ejemplo una unidad de negocio en sí, o a veces un conglomerado de varias tribus que son similares, o sea, que tienen mucha sinergia.
estructura mínima de cada proyecto, y antes de liberar esas aplicaciones para producción para la primera vez, vamos por una aplicación nueva, no hacemos acompañamiento de Features en producción, el equipo que nos pasa por eso, pero si alguien va a crear una aplicación nueva, un servicio nuevo en la empresa.
ese paso por avaliación mía. Si este proyecto atiende al mínimo de estructura necesaria, tecnología, arquitectura, ese servicio realmente es necesario. Porque a veces falta de visión de todo, o está fragmentando de más algo que no debería fragmentar, o está...
haciendo otra cosa y acabo necesitando una evaluación. Antes de ir a la producción por primera vez, acabo teniendo una evaluación. Así que básicamente funciona esta estructura hoy. No, perfecto. Tengo una pregunta también al respecto de ese día. Voy a traer el caso de lo que está sucediendo en PagBank.
El CISD es solo fuera del horario comercial. Entonces, piensa que has trabajado todo el día y solo haces deploys. después de la medianoche, entre la medianoche y las 6 de la mañana. Entonces, calculas el impacto del tiempo de entrega de las funciones. Me gustaría saber cómo está esta línea de CI y CD.
la política de ser asidio dentro de Acredita, si se ha estimulado una frecuencia mayor de deploys, una mejoría del proceso para que las personas... puedan entregar las funciones con seguridad varias veces al día o no, para evitar problemas, entrar en una línea de restricción.
de deploy, ¿sabes?
y ya está en producción, continuo, no hay aprobación para ir a producción, hay aprobación para hacer encima del pull request y una vez que yo hago un merge, rodo el pipeline y el proceso de deploy ocurre automáticamente. Todo el pipeline de CI y CD es con Git-reback y los deploy son hechos a través de Kubernetes que hace el deploy automáticamente de los pods.
y hace un balanceamiento automático para hacer distribución de tráfico también, ¿no? Entonces, sí, hoy es estimulado, cuanto más continuo sea, mejor. Existen restricciones, ¿no? En algunas épocas del año que colocamos, por ejemplo, pero son puntuales, basados en alguna necesidad de negocio, de entrega. Y muchas veces quien pone esa restricción es el equipo de ingeniería para mantener el negocio seguro. Para evitar la variación. Tenemos otros de releases, que son mobile. Mobile no tiene mucho que hacer.
Acaba siendo un release que es una vez por semana que hacemos un diploma. Es una restricción de las propias tiendas. pero no se puede hacer un deploy y generar un SDK, generar un APK nuevo de Android a cada merge y hacer un deploy, es un poco malo, ¿no? No, eso es verdad, eso es verdad. Oboe acaba siendo un deploy semanal, ¿no? Entonces junta un montón de features, hace un release y manda.
Pero de alguna manera es así que está funcionando hoy el Pipeline. Entendido, bueno, muy interesante. Para mí esto ya es la vida. Una última pregunta aquí de mi lado. Comenté con Marçan y le pregunté cuáles serían los grandes desafíos de ingeniería en su visión como director. Qué es lo que siente y qué es lo que necesita.
se preocupaba todo el día y me dijo que era más eficiencia, aumentaba la velocidad de entrega y tenía la cuestión de eficiencia allí. Entonces yo quería tomar su visión más técnica. más en el día a día, cuáles serían los grandes problemas que cuando te sientas y miras y dices cuáles son los grandes problemas que yo aquí acabo necesitando resolver, pero no tanto relacionados con el de la mañana, obviamente necesitarás resolver los problemas aquí.
que una acción endereza, ¿no? Allí hace parte. Pero que tú miras y dices, no, los problemas que hoy veo y enfrento en ingeniería aquí, para que yo mire y diga, no, tengo habilidades para eso, no tengo, va a ser un desafío interesante. A ver cómo puedo contribuir en eso.
para poder normalizar y juntamente con la transformación ser más eficiente y aumentar la capacidad de emprendimiento Hoy, parte de nuestra unificación tiene que ver con la tecnología, con la forma en que la ingeniería fue construida. En el momento de Acreditas, expansión, expansión, expansión, el negocio sigue en su camino. Ahora tenemos que convergir, unificar y reducir esa duplicidad.
Este es el mayor desafío que tenemos hoy dentro de Acreditas. Y ahí, junto con eso, con toda la parte de normalización, de infraestructura, de aplicaciones, hay el uso de la IA, ¿no? Entonces, cuanto más padronizado tengamos nuestro ecosistema en algunos puntos, más rápido podemos acelerar el uso de IA para resolver las cosas, ¿no?
Ahora, si cada aplicación trabaja de un modo diferente... Tenemos un problema de enseñar a IA 300 maneras diferentes de resolver el mismo problema. Es verdad. Lo pasé bien. Como dije, 4 sistemas conectados. ¿Cuál es el sistema legal para resolver el pago de explicación, que en tesis es solo dividir valores? Cuando se miraba, cada uno resolvía de su propio modo y tenía conceptos distintos. No es simple, lo entiendo. Lo entiendo bien, no es simple.
Esta era mi última pregunta, Aurelio. De mi parte quedó todo claro, si quieres aprovechar y preguntar más, con la voluntad. Solo repare que no preguntaste sobre observabilidad, pero si quieres preguntar, con la voluntad.
Y es eso, creo que es Yago el que va a hablar contigo después, ¿verdad? Eso es. Sí. Bueno, terminamos entonces. Bien. Muchas gracias, gracias por el tiempo, gracias por las preguntas y por la oportunidad. Gracias, gracias Marcelo. Gracias, buena suerte, buena semana.

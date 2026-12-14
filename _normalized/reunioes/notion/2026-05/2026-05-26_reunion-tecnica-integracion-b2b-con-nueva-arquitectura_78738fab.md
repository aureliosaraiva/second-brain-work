---
title: "Reunión técnica: Integración B2B con nueva arquitectura ‣"
date: 2026-05-26
datetime_madrid: "2026-05-26 14:02"
datetime_brt: "2026-05-26 09:02"
source: notion-meeting-notes
notion_page_id: 36ced3be185b8053acc3f9b878738fab
notion_url: "https://app.notion.com/p/36ced3be185b8053acc3f9b878738fab"
series: Avulsa
type: Discovery técnico
language: ES
topics: [B2B, Nova esteira, AutoEquity, Arquitetura]
people: []
has_summary: true
has_transcript: true
transcript_words: 7285
raw: _raw/reunioes/2026-05-26_reunion-tecnica-integracion-b2b-con-nueva-arquitectura/notion-78738fab.md
raw_id: reu-2026-05-26-reunion-tecnica-integracion-b2b-con-nuev
---

# Reunión técnica: Integración B2B con nueva arquitectura ‣

## Resumo

### Acciones e items de seguimiento
- [ ] Leo revisar el backlog de B2B e identificar dependencias con la estera antigua que deberían ser despriorizadas
- [ ] Equipo comenzar descubrimiento técnico detallado para mapeo de integración B2B
- [ ] Mapear eventos de los steps de la nueva estera a los webhooks para partners
- [ ] Ronaldo consultar con Tati sobre agenda para GT del viernes
- [ ] Leo proporcionar datos del breakdown de leads manuales vs. API
- [ ] Implementar funcionalidad de link para envío de documentos en la nueva app pública
- [ ] Leo dar update sobre timeline de adaptación B2B para la próxima semana
- [ ] Paloma presentar resultados de investigación con partners en dos semanas
### Cambios en la arquitectura B2B
- Los componentes de plataforma que necesitan B2B ya no se conectarán directamente a servicios como Pricing
- Toda interacción pasará por el orquestador y el step de la API, quien decide las próximas etapas
- El objetivo es que al menos 50% de los leads B2B pasen por la nueva arquitectura a mitad de Q3
- Meta de 90% para fin de año es alcanzable enfocándose en B2B API sin migrar el portal
### Flujos de integración B2B
- **Tres operaciones principales:**
	- Elegibilidad: Validar CPF del cliente antes de cualquier acción, filtrar preaprobados
	- Simulación/Oferta: Prellena más datos, obtiene valores de tasa, parcelamiento, valores máximos
	- Propuesta: Formalización que crea el lead y entra en la estera de APU
- El B2B API bate en las APIs internas de Acreditas, similar al conjunto de datos de leadform
- Cuando se crea la propuesta, no hay garantía de que los valores de la simulación se mantengan
- Existe un flujo de autoservicio donde el lead del partner es direccionado al área logada de Acreditas y el cliente sigue como un cliente estándar
### Análisis de volumen y priorización
- **Volumen de leads de Auto Equity (últimos 6-7 meses):**
	- API: 719,000 leads (97% del volumen)
	- Portal del partner: 20,000 leads (\~2,877/mes, 3% del volumen)
	- Link taggeado: 1,591 leads
- **Originación del portal:** Media mensual de 1.461.000, considerado bajo para el esfuerzo requerido
- **Recomendación:** 100% del foco en B2B API, no priorizar el portal del partner en este inicio
### Portal del partner
- Permite crear propuestas llenando datos como leadform
- Documentos actualmente se envían por e-mail al analista de Acreditas, quien los sube al back-office
- La funcionalidad de envío de documentos existe pero los partners no la conocen o usan
- El portal es más un problema que una solución actualmente - genera mucho trabajo manual
- Los partners prefieren solo ver el estatus, no enviar documentos ellos mismos
### Reglas de comunicación con clientes
- Cada partner tiene reglas específicas de opt-in para comunicación con clientes
- Algunos partners no permiten ninguna comunicación de Acreditas con sus clientes
- Otros permiten comunicación solo después del contrato cerrado
- Si fue lead de Acreditas primero y después de partner, se puede comunicar desde el comienzo
- Necesidad de implementar gran base de Opt-in para controlar estas reglas
- Canal de préstamos necesita intercetación para estas reglas
### Persistencia de datos y consultas
- B2B actualmente persiste datos en tablas de propuestas, ofertas, con información de Acquisition ID, Application ID
- Guarda JSONs del retorno de pricing con términos, parcelamientos, tasas
- Posibilidad futura de deshidratar la base de B2B y consultar directamente de plataforma
- Por ahora se mantendrá la persistencia actual para evitar complejidad de migración
### Mapeo de estatus y eventos
- Necesidad de mapear eventos de la nueva estera (Step API) a webhooks que los partners ya comprenden
- La estera nueva es diferente de la actual - puede no haber correspondencia exacta de todos los estatus
- Importante considerar estatus macro más importantes como "pendiente de documentación" o "en análisis" en lugar de cada step individual
- Dany Laini tiene el diseño actual de mapeo que necesitará cambios
- Paloma está investigando qué estatus mostrar a partners en el portal
- Reunión en dos semanas para revisar wireframes con la nueva timeline de estatus
### Comisionamiento de partners
- Actualmente se hace mediante planillas, no por el portal
- Víctor maneja PicPay y Gringo con reuniones semanales mostrando resultados en planilla
- Partners siempre están verificando si alcanzaron las metas
- La información también existe en QuickSign
### Consideraciones técnicas adicionales
- Elegibilidad hace consulta activa en Core para verificar si hay lead activo para el CPF
- Todo el resto de operaciones funciona por eventos: políticas, recibimiento de análisis de crédito, PQ
- B2B ya debe estar recibiendo eventos biológicos del nuevo flujo, solo filtrando por source
- Esto permitirá hacer roll-out del 1-2% de B2B rápidamente para probar el flujo de API y eventos
- Priorizar implementar link para envío de documentos en la nueva app pública
### Timeline y próximos pasos
- **Q3:** Entregar adaptaciones B2B API, resolver problema del nuevo package
- **Meta:** Al menos 50% de leads B2B en nueva arquitectura a mitad de Q3
- **Meta Q4:** Comenzar roll-out agresivo de 10-20% de todos los leads de auto, no solo B2B
- Necesidad de que equipo de partnerships entienda que es un cambio de proceso necesario
- Próxima semana: Leo proporcionará comentarios sobre timeline y capacidad para adaptación
- Viernes: Alineamiento semanal para updates y desvíos

## Transcrição

Vamos a esperar a ver a alguien
Ahí hay mucha gente confirmada, pero no sé si van a conseguir verlo. Tiene que ver si hace sentido, porque si no... Hay a Ronaldo, a Regis... y el Pablo A, pero no sé si van a conseguir entrar, y el Carlos.
¿Crees que podemos comenzar, Shinon? Sí, por aquí sí. Vámonos.
Y nos vemos en el próximo vídeo, ¡hasta la próxima!
Yo puse este pato aquí para que nos cambiemos de idea. Yo vi después en un canal de Pichu Pichu las estructuras que Shinon mandó allí, algunos puntos. Pero quería ver si realmente estamos alineados sobre lo que realmente necesita ser hecho aquí en relación a B2B. Porque lo que da la impresión es que vamos a conectar con algunos componentes de plataformas que necesitan B2B, pero no sé si está claro que ustedes no se conecten más a esos componentes de plataformas directamente.
No llaman más a Pricing directamente, no llaman más a una serie de componentes directamente. Acaban necesitando toda una interacción alrededor de la aplicación, incluso alrededor del orquestador. Entonces, quien decide las próximas etapas, todo eso viene a través del orquestador, a través del step de la API.
Así que creo que hay varias mudanzas ocultas que tal vez estemos superficando en el proceso de integración con B2B. Y yo quería repasar nuevamente el modelo técnico para que podamos discutir y enterarnos aquí encima. Bua
Gracias, Aurelio. Tenemos dos puntos que son muy críticos en cuestion de valores. Uno es Batman Price directo, el otro ya está batallando en Perú. ¿Cómo que ficaría hoy para gente chamar, por ejemplo, elegibilidad? Saber si el cliente del parcero es elegible o no, ¿a dónde a gente va a meterle eso en la aplicación?
Y el otro escenario es para de facto simular, en la simulación de donde a gente pega de facto un valor, parcela, taxa. Y eso también, la lápiz, ya estamos usando para ver dónde estaría esta consulta hoy en la nueva estructura.
Disculpe, no tengo el contexto del comienzo de la jornada de B2B, así que no sé si vale la pena repasarlo, después lo pego con alguien.
Yo no tengo un diseño aquí, Renato, pero para B2B funciona lo siguiente, el parcero B2B de Acreditas tiene la opción de validar si un cliente de él es elegible antes de hacer cualquier cosa aquí en la credición. Yo tengo que tener una base de CPF antes de simular, crear propuestas o seguir en la estera.
Yo puedo tomar una base de CPF, el compañero puede tomar una base de CPF y bater en una API llamada elegibilidad para que ella ya comience a filtrar si ese CPF es favorable o no, si él tiene un preaprobado o no, cuáles son las condiciones de ese CPF, porque muchas veces...
es para generar una simulación o crear una propuesta, se necesita de muchos datos. Ahí, solo con este CPF, se hace un filtro allí. Esa es la elegibilidad. Si no quieres usar la legibilidad y quieres brincar con parcelas, taxas y valores, vas a la fecha de simulación, que se llama aquí.
Offer barra simulación, simulación y oferta. Nesta, usted ya preenche más dados, ya medio que cuasi cría una propuesta, pero en ella usted tiene valores de taxa. el parcelamiento, el valor total, el máximo que se consigue, es la simulación mismo. Puedes cambiar el número de parcelas. Esa ya es la simulación, pero aún no es nada formal.
Y la propuesta ya es la formalización, que es tipo, ok, yo quiero entrar, simulé aquí, me gustó, ahora vamos a crear el lead, vamos a avanzar en la esfera de la APU. Ahí es la hora de crear propuestas, pero si creas propuestas, A gente no llama a ninguna operación de price, de valor, porque ahí a gente crea el lead y manda para el P.U. Ya es parte del P.U. cuando a gente crea la propuesta.
También hay que crear el lídio.
En algunos casos, anexamos la oferta, la simulación que seleccionó, pero no hay garantía de que ese valor o aquello en la propuesta puede ser otro, que la prueba en la propuesta puede ser diferente. más de quien devuelve o la simulación va a ir perto.
¿Y el canal de integración es un API para el compañero o es solo una jornada? Es un API. Hoy tenemos el portal del compañero. que también usa B2B API, las informaciones vienen de B2B API, y tenemos B2B API que es nuestra frontera, nuestro BFF con sistemas del parcero.
Ahí el B2B API que bate en las APIs internas, acredito. ¿El B2B API bate para crear el lead, para crear la propuesta? ¿Bate sólo en Acquisition o bate más cosas para la propuesta? Yo creo que debe ser el mismo conjunto de datos que recibimos cuando viene un uniforme. Sí, la misma cosa.
La diferencia del compañero es que tiene más opciones de simular, de validar un CPF que un leadform. Un leadform es preencher un criolítico a poco. mandó papel y acabó. Ya en el parcero, en el B2B, él puede primero validar la legibilidad del CPF, él puede simular muchas veces sin crear ningún lead. Ahí sí, en la hora que él crea la propuesta, que es crear el lead.
¿Tiene la información de la simulación allí? No, no. Existe, es sólo allí. Sólo el valor pretendido, ¿no? Sí, sólo el valor pretendido. Por eso digo que cuando crea una propuesta, incluso si anexa una simulación, una oferta, Nada garante que va a ser aquel mismo parcelamento, aquellas mismas cosas.
Cuando se aperta ya existe la base de dados, en el caso del video.
cuando él está dentro de una estera rodando, ¿no es así? No, no es una estera rodando, es una revista usuaria, porque hoy...
Lo del compañero pasa por el login, si ya tiene un account, recuperamos su ID de account en Persons y lo direccionamos al login, cuando hay un flujo en el que el Bit sale del compañero y viene a nuestra área logada. Sólo hay un compañero que hace esto hoy, que es el BitBay, no es Redis.
No sé si hay más, pero lo que sé es que solo el PicPay hace esto, que es que después de que el PicPay crea el lead para nosotros, él direcciona ese lead para nuestra área lograda de créditos para aprovechar las funcionalidades que tenemos allí. Ahí hay dos escenarios. First account, que el cara nunca tenía una cuenta con nosotros. Hacemos un login transparente, él ya entra logado. Y el cliente que ya tuvo lead, ya tuvo algún fluxo con acreditas antes, nos direccionamos al login, él hace aquel passwordless, ¿no?
Sigue el token en el e-mail. Haz un login y entra en la área logada. Este es el fluxo de hoy.
Bueno, en resumen, estoy entendiendo que acaba cayendo en la jornada que creamos en la nueva arquitectura. Entonces, hay estos pasos antes de la parte del B2B. que o es vía parcero, o él interage, pega algunas informaciones a más, pero de hecho él llega a crear un lead como si fuese un cliente entrando en la jornada.
como si lo hubiéramos rellenado uniformemente, por ejemplo. La diferencia es que hay un source, un atributo llamado source, que viene en el código del compañero.
Só linkando lo que estamos queriendo en la nueva arquitectura, la bifurcación sería bien en aquella parte después de la TQ. Él cae siempre en el mismo escenario, estoy entendiendo. Estos líderes de B2B acaban cayendo allí también. Donde hoy estamos solo en el perfil de oro, pero podríamos traer a estos clientes también a la nueva arquitectura.
Yo no entendí, porque va a ser un evento de acquisición de lead creado, Abel pega ese onboard de ese lead y lo crea. roda pq, aparentemente hasta ahí es todo igual para gente, no muda tanto.
No está claro quién completa el hashtag de la estrella, si no es el lead de B2B, por ejemplo, el propio cliente, por ejemplo, el tío de Serasa, fue al aplicativo de Serasa, hizo un lead, una simulación. Bueno, me gustó una propuesta aquí. Yo clickeé, me gustó esta propuesta, y él va a crear un sitio de adquisición.
¿Dónde es posible que el cliente continúe solo? ¿Puede entrar en la experiencia de Acreditas y hacer la biometría, hacer el documento? ¿Recibe un nick para eso o cómo vamos a hacer ese punto? En la mayoría de los casos, cuando es partner, el analista del partner es el que hace eso por el portal del partner, o directo con...
la comunicación con la análisis de créditos, envíos de documentos por e-mail, inclusive hay una funcionalidad que está priorizando de melhorar esta estructura de envío de documentación. En la mayoría de los casos es de esta forma, pero para estas integraciones donde el compañero dirige su lead para nuestra área logada, el cliente propio sigue el flujo como si estuviera siguiendo el lead de forma.
envío de documento, sigo en la estrella, veo el visual, todo en la área logada, como si fuera un cliente de Acreditas. Ahí hay estos dos fluxos, lo que es intermediado por el analista del partner junto con el analista de Acreditas. una troca de informaciones allí, envío de documento, preenchimiento de cosas. Ahí yo acho que el analista de créditos preenche eso directo en el back-office de la BU, si no me equivoco.
Y hay esta cuestión de un autoatendimiento, donde el lead del compañero es direccionado a una sala alojada y él sigue como si fuese un lead creditivo. cliente predispadrón.
y hacer la simulación. En esta elegibilidad y simulación, era interesante usar lo mismo que usan en el perfil oro, porque... Nuestra elegibilidad, ya podríamos mostrar parcelos, por ejemplo, el perfil oro, que tiene una super facilidad de ingresar más rápido, ya sería algo interesante.
Y en la simulación, probablemente el perfil otro. Hay condiciones mejores, taxas mejores, valores mayores, no sé. También sería interesante. Estamos usando la misma fuente de información. es que técnicamente no tenemos el concepto de libertad de la nueva izquierda. Tenemos la análisis de crédito y tenemos la PQ.
Pero no hay un concepto necesariamente de elegibilidad en ese punto. Yo creo que esta política acaba siendo diferente para que la gente viva. y porque nosotros rodamos la pequeña, que roda antes de la estrella y después la preanálisis. Es como un conjunto de políticas, APQ, análisis de crédito y una serie de licencias. Si el cliente pasa en todo, entra en la escena nueva. Si no pasa...
Es un filtro de roll-out, no es un filtro importante para nosotros, si lo pensamos en términos de propagación. Solo estamos usando... Sólo tenemos algunas características de algunos clientes que llamamos perfil oro para el roll-out, pero a medida que añadimos capacidad en el ministerio, vamos removiendo estos filtros de perfil oro. O sea, no voy a aceptar más solo perfil oro, voy a aceptar cualquier tipo de perfil.
Entonces, incluso para el compañero, es relevante saber si es perfil oro o no. porque tal vez eso puede poner reglas complejas en nuestro juego.
Solo una pregunta, cuando comentaste sobre el autoservicio que el cliente puede hacer, que no es a través de... vía atendimiento, el cliente mismo se está autoservando en la parte del compañero. ¿Él lo hace por dentro del portal o lo hace en nuestra jornada padrón web?
en nuestra jornada padrón web. Incluso, una vez que el link fue creado por B2B, y creamos su account aquí, si por curiosidad acesa Si usted manda créditos y intenta preencher un uniforme, a gente va a identificar que él tiene una cuenta y diría automáticamente, direccionando el plugin. Él fez el plugin, él seguía la línea, va a mostrar para él la oferta.
la propuesta, él puede clicar, avanzar, o que aceptó, está faltando un documento pendiente, puede enviar por allí también. Entonces, hay toda esta dinámica también que... Miesmo que venga por B2B, si por algún motivo va a nuestra área, también se logra y cae en la área lograda para seguir funcionando al cliente.
La diferencia de B2B es que solo tenemos unas integraciones para permitir que el compañero crea simulaciones y propuestas por API y también pueda hacer algunas operaciones en el portal de compañeros, que es listar las propuestas del propio compañero. ver algunos estatus, cómo está avanzando los leads de él, es más en ese sentido, pero la creación del lead y el avance posterior es igual.
Y el flujo que es manual, por ejemplo, tiene un asistente de lado a lado y el flujo es manual.
¿Qué es posible hacer? ¿Qué no es? Déjenme mostrar cómo es este portal para que tengan una idea.
Este aquí es el portal del compañero. Generalmente todos los compañeros lo usan, pero quien hace más operaciones manuales es el compañero más pequeño. que no tienen recursos financieros suficientes para implementar toda una estructura de aplicaciones, sistemas, integraciones, y, generalmente, ellos lo hacen todo por el portal.
Aquí, por ejemplo, tengo una cuenta de teste que tiene autorización para trabajar con productos de inmóvil en garantía, financiamiento, y vehículos en garantía. Aquí, por ejemplo, son mis propuestas de teste. Aquí muestra... el nombre de mi cliente, el CPF, la etapa en la que está en la esfera, el estatus y la data de creación. Puedo clicar aquí y ver más detalles.
¿Qué es lo que hizo? ¿Simulación? ¿Puedo crear una nueva propuesta? Escojo aquí el producto. ¿Puedo preencher como si fuera un uniforme? ¿La misma cosa? va avanzando en las etapas, se convierte en una propuesta y entra en la esfera normal de la biblia, como si estuviera creando un libro, normal por el libro de forma.
¿Qué es esta etapa? ¿El compañero manda el acento H del cliente para nosotros? ¿VIPA? ¿Todo manual? ¿Qué es eso? Hoy, por ejemplo, en el documento se vistoría. Yo, por ejemplo, si yo fuese un parcial de acredito, yo pegaría todos los dados de mi cliente aquí, foto, CNH, comprobante de GD, esto.
mandaría por e-mail, por analista, por mi contacto ejecutivo de Acreditas, que está aquí, mandaría para él los documentos de allí de... test, cpf, papapá, ahí el analista acredita internamente avanzar con estos datos, estas informaciones. Por los detalles de la propuesta, ¿no se puede enviar también el documento? ¿Aquí? No, no llegamos a hacer eso. Yo creo que sí.
Hasta tiene una estructura sacuática que no es utilizada, ¿no es así, Leo? Está priorizando una funcionalidad de usar la documentoscopia del equipo de Trush. Tenemos ya un plato con ellos. para automatizar esto, enviar, hacer una análisis automatizada de IA, para categorizar la calidad del documento, el tipo de documento y...
y eso está integrado con la historia de la vida, pero todavía está en estudio. Bien, eso para alto, porque para home creo que tenía como enviar documentos. Sí, aquí está, en realidad hace un envío aquí, eso yo ni siquiera sabía. Sí, entonces, me recordaba que Iná había hecho eso, por eso pregunté. Hicimos un estudio sobre ese envío.
enviamos para alto y para home también. Nosotros nos levantamos de cómo estaba siendo agrupado eso en el medio ofice, que era una problemática, porque enviábamos y ellos iban desagrupados, y ahora van en los grupos de documentos de la ficha del lead. Porque esta tiene documentos, ¿verdad? Sí. Tenemos esta función, pero los compañeros no la usan. Al final del día mandan por e-mail.
y los consultores adicionan directo al Mideo, el consultor acredita, adiciona directo al Mideo. Es otro ejemplo del que hablamos ayer, de feature que existe, pero el compañero ni siquiera sabe que existe. Nosotros lo lanzamos, pero no explicamos completamente.
Porque no es el cliente quien resuelve, quien resuelve aquí es el consultor del compañero. Y en la peor de las hipótesis, el consultor del compañero manda al consultor CREDITAS, y el consultor CREDITAS sube el documento. ¿Existe alguna restricción del tipo de partner, desde enviar un SMS con el link de la propuesta y la persona acceder y ella misma enviar el documento de ella por sí sola? Aquí es mi visión comercial, ta Aurelio, de lo que yo ya tenía de contacto un poco.
El parcero corta a varios jugadores, y ahí va un poco de la índole de cada parcero, ¿no? Él no necesariamente abre para el cliente todo lo que le pegó de oferta. Él hace un mix de la mejor condición para el cliente y para él. Entonces, a veces, no sé...
Si Acreditas está con algún incentivo o algo que lo favorezca a cerrar más aquí, él va a priorizar mostrar ofertas de Acreditas. No sé, otro jugador está con... una meta de que se cerró cinco contratos al mes, ganó una viaje a Disney, él va a priorizar otro contrato, aunque las condiciones no sean las mejores.
el compañero no siempre va a querer mostrar todo lo que está contando para el cliente. La experiencia de Home Economics, ya he oído un poco de eso, no sé si es igual, pero imagino que debe ser. ¿Cuál es el perceptual de este tipo de lead versus el que mandamos el link? ¿Tenemos esta información, Leo?
En parceros. que ellos hacen ese proceso ahí, mandan PDF, mandan todos los documentos por e-mail para hacer ese proceso. Auto casi nada, porque casi todos los clientes de auto son vía API, pero home es... Es inversión proporcional, casi todos hacen este ROME y AUTO no. AUTO, ah ok, bien. AUTO BAPI. Vamos a sacar ROME de afuera porque ROME por el momento no funciona.
Yo creo que son un 5% de todos los líderes de alto de compañeros que pasan por el portal. Son solo los compañeros que no tienen constorno. que son los parceros menores que no están integrados en la API, pero es algo muy básico. Déjame até pegar aquí, yo tengo este número, déjame solo recordar dónde lo presenté.
Yo mandé para Tati, yo tengo ese número, pero puede ir, yo ya paro de grabar. porque Ronaldo explicó un poco y Guiota por su caso. Después de que esté todo listo, es solo asignar el contrato. Ahí es la hora en la que el compañero va a envolver al cliente. Guiota, tengo una propuesta bacana aquí para ti, el valor es X, pero ya está todo listo.
Entonces, el cliente tiene que asignar el contrato y ganar la grana. Hasta esa parte, él no quiere saber, ni quiere estar simulando con nosotros aquí, pero él entiende todos los datos de su cliente. para poder enviar. Y también hay los grandes, creo que, si fuera el BTG, él es el que dijo que no quería recibir ninguna comunicación de crédito con los clientes y hay mucho riesgo. Casi todos, cada compañero tiene una regla de comunicación. Hay compañeros que solo podemos...
contactar después de que el contrato esté cerrado. Hay compañeros que, si hubo un lead antes nuestro y después de ellos, podemos contactar desde el comienzo. Hay muchas reglas de compañeros. Pero nos contactamos de este modo porque... Home es suprimido, si es B2B no manda ninguna comunicación, está bien saber eso. Sí, nos comunicamos porque si él es un lead de parcero, pero antes fue un lead de créditos,
podemos comunicarnos. Si él es un líder, que es el primer líder de él y es de parcero, no podemos comunicarnos. Hasta que estamos discutiendo una cuestión más compleja, que es que nos enviamos una comunicación al PicPay cuando no deberíamos enviarla. Só que era una gerente super senior lá que estaba testando el fluxo. Deu un BO enorme, ahora estamos con un proyecto gigante de Optin.
Y ahí vamos a tener que implementar todas las reglas en esta base de Optinin. Y cada parcero, hasta el equipo de parcerías, cada parcero tiene un tipo de direccional. Entonces aquí también hay, no sé si esto aquí no convierte en lo que estamos haciendo, pero vamos a tener que hacer un desarrollo de una gran base de créditos de Optin1.
para controlar con estas regras de negocio quién puedo hablar y quién no puedo.
Ese es el punto de intercetación que necesitamos en Banal de Préstamos.
Todas ellas están previendo parcerías también, ¿verdad? Mirando todas estas reglas aquí, no sé si quedó claro en esos puntos. Yo creo que no, y yo creo que ellos tienen muy poco control sobre estas reglas, porque no es la primera, no es la segunda, no es la tercera vez que da este problema.
Meio que ellos se comunican y ven lo que sucede, la mayoría de las veces no da problema, pero algunas veces, como BTG ya dio, como PicPay ya dio, ahora de nuevo... Ellos comunican, incluso sin poder.
Otro punto de duda, mientras Leo busca el archivo, relacionado a la comisión. ¿Ustedes tienen un dominio de cómo es hecho este proceso? Porque hoy imagino que debe haber algún relatorio, que no sé si tenemos alguna interfaz para el compañero. o si mandamos por e-mail mismo, alguien en fin de mes gere ese lugar y manda para él, para él saber cuánto le va a receber.
porque va a cambiar la fuente de datos aquí, ¿no? Imagino que antes el usuario iba a consultar eso en el core, los clientes cerrados, y ahora va a pasar a consultar en una otra estructura.
Es un punto importante porque hoy ellos viven como vía aquisitiva.
Aquí son los datos de los últimos seis meses. Entonces, Lidys de Altoay, que yo tuve API, fueron 719.000. Lead via portal do parceiro, 20.000. Da más o menos para que a gente tenga la proporción. E via link taggeado, que es lo que ya puede rodar ahora, fueron 1.591.
Este ya lo podemos usar porque pasa por el formulario B2C con un link taggeado que normalmente es vivo con 99tech.
Pero la duda de ellos, Leo, es la origen de estos datos. ¿Dónde estamos alineando el límite creado aquí con la propuesta aprobada, ese contrato asignado? Pero son dos dudas, creo que esta es importante también, porque el portal del compañero parece ser bastante complejo.
se ha adaptado para la nueva estera. Entonces, hasta en un recorte inicial de valor, tendremos que priorizar la API, que parece que está mucho más en la cara de Google. que de hecho poner una energía en el portal. El portal es una discusión más amplia, si deberíamos tener soporte en él, si vale todo ese esfuerzo.
o tal vez una versión más simplificada 97% de los leads B2B de AutoEquity es vía API Si tenemos la meta de 90% hasta el fin del año, si no migramos el portal hasta el fin del año, si decidimos que es algo que veremos el año que viene, todavía podríamos llegar a esa meta del 90%.
Así que concuerdo con Ronaldo, el foco debe estar en el B2B API, pero no podemos ignorar el portal del compañero porque todavía hay algunos compañeros que necesitan de él para originar. Pero para mí hace sentido esta dinámica que comentó Ronaldo, enfocar en lo más simple y reportar que por la complejidad del portal del compañero no es la prioridad ahora.
y que necesitamos ayudar, porque allí tendríamos que crear una esfera prácticamente 100% manual. y no sé si es lo que queremos, y no solo eso, es un proceso un poco duro, el consultor manda un e-mail a un consultor interno que copia el documento, juega en el idioma y hace la análisis. ¿Por qué no lo hacen ellos?
directamente en el portafolio, directamente en el punto, y el consultor interno nuestro solo acompaña el proceso. Entonces hay algunos puntos para explorar. pero no pondría energía en esos 3% en este inicio, solo en B2B.
Y hasta nos vemos, ¿no? Cuánto vale la pena, si no llegamos al final, tal vez... Espera, mira, hay 5% aquí. ¿Cuál es el volumen de la jurisdicción? 5 millones por mes. ¿5 millones? Joder, vamos... Chau, chau, paciencia. No significa que nos vamos a perder, a veces, ¿no?
Pero está aquí, ahora... para este público hay que ir por el autoservicio. Peora nuestra relación con los parceros que mejora. Porque la persona manda un e-mail para el equipo de parcerías de Acreditas. Esa persona va a recibir 100 e-mails. hasta que ella agarre los 100 e-mails, baje uno por un documento, suba al MDO, entonces la esfera se mueve, actualiza el link, actualiza las informaciones en el portal del compañero, o el compañero...
no lo creen, no miran el portal del compañero. Entonces envían una mensaje al equipo de parcerías para ver cuál es el estatus del líder. Hoy, el portal del compañero es más un problema que una solución. Aquí, si vamos por una línea como esta, quien tiene que enviar es el cliente, y el compañero solo entra en el portal para acompañar el estatus, creo que es el sueño de su vida.
No hacer nada en el portal, el portal es solo para entrar y tener las informaciones que necesites. Solo para ver como funciona el cliente. Solo para ver el estatus, donde trajo, porque trajo para poder decirle al cliente, cliente, entra aquí y manda este documento que mandaste mal.
Eso es lo que el compañero necesita saber. El compañero no quiere estar enviando documentos, porque eso le da más trabajo. Es siempre más fácil enviar un e-mail y que alguien lo haga por él, porque ellos no entienden. Creo que la mayoría, hicimos una entrevista con más de 10 compañeros, ninguno sabía que había este negocio de enviar documentos.
Tanto que yo no sabía también, porque yo descubrí el portal de Parcero hace poco tiempo, descubrí en cuanto conversaba con ellos. Yo ni sabía que tenía esa feature de enviar el documento. Entonces, ellos ni saben que tiene. A veces, ellos ya podrían estar haciendo.
Entonces creo que el portador no es tan crítico. Hubo una época en la que no se integraba, o no se integraba muy bien, algo que ustedes explicaron. Porque recuerdo que los documentos eran enviados para la Home, eran enviados los documentos. Pero el proceso no avanzaba, porque no estaba clasificado o no venía para el Core, para el Homecourt. Así que ese ajuste fue relativamente reciente. Por eso me acuerdo que tenía esa función.
Porque recuerdo ver una mensaje en los releases de esta evolución del equipo de B2B garantizando esa sincronía.
Pero Leo, ¿sabes cómo se hace esta parte del comisionamiento? Si es por el portal, si es algún relatorio que enviamos. Lo que yo acompaño es a Víctor. que tiene PicPay Gringo, que son los compañeros que originan PicPay Gringo y Serasa. Él hace un acompañamiento en una planilla.
que semanalmente muestra a su parcero, porque como son los mayores, tienen esa dinámica. Entonces, PicPay, Serasa, Gringo y Semparar, que es el mismo grupo, Él tiene una reunión semanal donde muestra los resultados y discute los resultados. Pero yo creo que el compañero también tiene acceso a esta planilla. Pero yo creo que es la planilla. Porque el compañero siempre sabe, siempre está cobrando, ah, no alcanzó la meta del día anterior.
Pero es una planilla. Yo creo que ellos no lo miran. ¿Vítor? ¿Vítor qué? Vítor... espérate Marielle Marielle. Ah, déjame enviar aquí.
Porque siempre que yo le pregunto, él muestra la planilla, él no mira ni en QuickSign, él mira en una planilla que él tiene, a pesar de tener en QuickSign también esta información. Vos sabes el punto del recorte, de ese 3% que va vía portal. Dijiste que hay 20.000 leaders que llegan vía portal.
20.000 en los últimos 7 meses, son más o menos 2.800 libres por mes en el portal de Parcero para Outwork, es que aquellos 20.000 eran en 7 meses y la mayoría en 7 meses, 2.000 libres solo. Si se puede hacer un recorte en la planilla mensual, si usted tiene una idea de proyección de valores, cuánto esto genera de receta por millón de créditos de originación,
Y hay más uno, no sé si vosotros lo tenéis, es que ¿cuál es la quebra? Personas que generaron un leach versus el consultor interno que recibió un e-mail con los documentos. Ah, eso necesito procurar. 2.000 libras, pero teóricamente solo 500 fueron para adelante y recibieron 500 e-mails de documentos. Porque imagina, 2.000 e-mails por mes con documentos es bastante cosa. Imagina, tiene un corte grande.
Sí, pero están extremadamente sobrecargados, no duvido que estén haciendo eso. Yo hice aquí la media mensal de LEED.
2.877 en los últimos 7 meses, y la media de originación es de 1.461.000, es poco. Es muy poco, no vale la pena hacer fichas. Es un pequeño parcero de API, el portal del parcero. No es desprezible, en fin, es un millón y medio, pero no es algo que deberíamos...
Creo que estamos gastando más energía aquí de lo que vale, pero tenemos que arreglarlo, no podemos dejarlo.
para estos compañeros, o si está allí solo porque es conveniente hoy, porque a veces el costo de implementar no es tan efectivo. Exacto. Voy a ver con Tati si ya tiene pauta para GT de Sexta. o si podemos encajar esa pauta, porque a veces ya tomamos ese tema Yo dejaría para después, Rinaldo. Yo solo llevaría por GT el corte que vamos a hacer de API.
el concepto de partner que no vamos a atacar en este momento y yo solo llevaría el tema de Luka con Luka y un discurso específico para discutirlo, no por la gente Mucha gente, ¿verdad? Sí, creo que mucha gente, pero yo llevaría el corte que vamos a hacer de B2B
Y eso creo que hace sentido. En el caso de acompañamiento de datos. Estoy hablando de API, no de un portal. ¿Sólo por eventos? Sé que hay eventos allí. ¿O también consulta de forma activa algo en el Core o algo así? ¿Ustedes saben? Tiene una estructura de Webhooks, ¿verdad, Rex? Sí, la estructura de Webhooks también es por evento. La única cosa que hace una consulta activa, de hecho, es el de elegibilidad. Ahí hace una consulta, si no me equivoco, en Core.
para verificar si hay un lead activo para aquel CPF, y todo el resto es para el evento, las políticas, el recibimiento de créditos de análisis. PQ, esas cosas, todo por eventos, y el webhook también. Ahí era aquella parte del mapeamiento de status que estábamos discutiendo.
¿Cuál es el estado de mudas? ¿Cuál es el evento que antes fue un evento nuevo? Tenemos que mapear ese evento.
Ah, entonces es notificación del pasaje. Teóricamente, si uno piensa, ustedes van a escuchar los eventos de TALAP, de la aplicación DESYSTEP, con las acciones. Ustedes van a traducir esto para... para los eventos de Webhook que los compañeros ya comprenden y ustedes van a disparar a un Webhook. De hecho, no es una replicación interna de sus datos.
Exactamente eso que dijiste. Inicialmente pensaba que era para hacer comunicación interna.
Y ahí dentro de B2B ¿cuánto que ustedes tienen de banco de datos salvando, replicando información? ¿Por qué me pregunto eso? Porque sería interesante ver la posibilidad de todo lo que estoy mostrando en el portal a la hora de que lo estoy exhibiendo o hasta el IPI de consultar información del lead.
Todo eso sea consultado directamente de una aplicación que es la fuente de la verdad. Esto sería un punto interesante, porque evitar tener que sincronizar datos parece peor.
Bueno, me gusta esa dinámica. Siempre es mejor exponer las informaciones directamente de la fuente. ¿Pero hoy cómo está? Hoy persistemos. ¿Persistimos con los datos correctos? Sí. Persistimos con la tabla de propósito. Persistimos con mucha información. Bohauer... No, Bohauer no, disculpe. Persistimos con algunos datos.
generales allí. Ahí, lo que nosotros tomamos de información del Acquisition, nosotros tenemos el Acquisition ID, el Application ID también, para tomar esta información y hacer estas referencias. Y también hay algunas persistencias de datos dentro de la tabla de ofertas, que sería de las simulaciones, que ahí tenemos también, si no me engaño, GoHoward, Collateral.
y los datos generales para crear esta propuesta. No sé si era este tipo de replicación que usted estaba preguntando o si era más algún otro.
Estatus, price, time, price, and long application. Teóricamente dentro de la estructura de vocês, vocês só precisariam salvar os ID de long application, e no máximo alguma informação de otimização de consulta, por exemplo, queremos trazer o nome e o CPF do cliente para poder listar mais rápido, não ter que consultar 3 sistemas diferentes para listar estas informações.
Estas informações realmente las replicamos. Por ejemplo, en la oferta, cuando tomamos los datos del precio, tenemos un JZombie que armazena el retorno de las propiedades. de los términos, de los parcelamientos, de las taxas, entonces hay eso también. Creo que no necesitamos cambiar eso ahora, creo que va a aumentar mucho la complejidad porque vamos a tener un lead creado hasta de X data, vamos a tener datos hasta otra data, solo IPI.
Creo que va a ser bueno pensar más adelante cómo deshidratamos el banco de datos de B2B. y él pasa a consultar información de plataforma. Esa es solo una curiosidad. Y pasamos a persistir, a medida que los líderes ciclan en la base, y así se vuelve viable hacer sin tener que tener ese control de quién está en la base y quién no está.
Y ya tenemos un buen identificador allí, así queda más sencillo de oculturar.
No sé si hay más, me parece que está ok.
necesariamente, ahí no está más el de vosotros, falta que hagamos un descubrimiento técnico realmente de integración más aprofundado. mapeando los eventos, las cartas que van a necesitar consumir, creo que hay muchas cosas. Hay que hacer tepara de step de la lab con los eventos que mandan a los pasajeros, creo que necesita tener ese tepara completo.
Creo que ese es un punto importante. Puede ser que no tengamos una correspondencia exacta. No tengo certeza aquí, pero puede ser que no exista una correspondencia exacta con todo lo que ustedes tienen hoy. Porque la estera no es exactamente igual a la estera nueva. Para comenzar, por ejemplo, no tenemos ningún evento de parche completa. No existe. No sé si usted tiene este caso. Teóricamente, no tenemos ningún tipo de parche completa.
Creo que vale también ese ojo. Podemos pasar la lista de los pasos que tenemos aquí, en la esfera nueva, de momento. Pueden estar surgiendo algunos nuevos, con perfiles nuevos. con el perfil actual yo ya consigo pasar esta lista de steps. Y es bueno ver si se encuentran, porque además de la compatibilidad de datos, creo que esta compatibilidad de...
de como ustedes mapeen un momento de la esteira para el cliente de hoy versus la nueva esteira, puede ser un desafío también.
¿Estamos centralizados en algún canal, chicos, para conversar SYNC? Hay un canal, AutoActivityTV, porque fue ahí que, inclusive,
Ah, tú estás en el canal. ¿Estoy en el canal? Sí, te he marcado el palabra. Gracias. En esta parte del Estado sería interesante, gente, pensar en alguna cosa que podamos informar a un compañero sobre cuál es el andamiento del Estado. sin estar preso a ese formato específico, ¿sabes? Viste que hay unas bolas aquí y ahí, nos prenden mucho al escenario actual de la B.U. Entonces, la B.U. cambia ahí.
Si no cambia aquí, se rompe, o siempre que cambian, tienen que modificar. Yo creo que sería interesante si tuviéramos algún mecanismo que mapease los datos y mantuviera al compañero informado sobre el progreso de su propuesta, pero si el adicional removió algunos datos, si fuese transparente aquí para nosotros.
y no quebrase esta traducción que estamos haciendo hoy aquí. En este caso, la estera es diferente. Vamos a mapear otro lugar, pero con certeza vamos a tener que cambiar ese diseño. que es Dany Laini que está allá, porque quiebra, ¿no?
un poco. Miesmo solo mirando los básicos, crecería bastante. No sé si lo queremos simplificar o no, pero aprovechando a Leo, creo que envolvería para saber qué es lo que vamos a exibir allí, ¿no? Eso es lo que estamos haciendo ahora, Aurelio. Paloma está trabajando en eso, porque hay lo que el compañero quiere ver, pero también hay lo que nosotros queremos mostrar.
Así que no puede ser todos los estados, aunque hay cosas que no queremos mostrar por LGTB, porque no es interesante comercialmente. Tenemos una reunión cuarta para presentar el resultado de la investigación que hicimos con los compañeros que usan el portal.
y en 15 días tendremos un aireframe con esa timeline. Entonces en este estereo podemos discutir eso. ¿Hay manera de mostrar estos eventos? ¿Qué no hay? Creo que tendremos que esperar dos semanas para verlo. Siempre tendremos que guardar a tu lado lo que mostramos y lo que no mostramos. Infelizmente, creo que tendrá que ser así porque no queremos mostrar todos los estatus.
porque no va a tener ninguna información en el lápiz. Esos son los pasos disponibles por los pasajeros.
O tener también estatus más importante, por ejemplo, envío de documentación. ¿Eso no cambia? todas las estrellas tendrán que enviar documentos y, no sé, asignatura de contrato. En todas las estrellas tendrá el momento de asignar el contrato. Yo creo que son los más importantes tenerlo, porque en medio de eso ustedes pueden adicionar, remover, cambiar, pero para nosotros aquí es...
Ahora hay que enviar documentos, ahora hay que asignar un contrato. ¿Sabes? Pero eso, para que no estemos... Ahora esto, ahora eso, ahora esto, ahora eso. El tipo ve tantas cosas, y todas las veces estamos haciendo este depára. No sea muy productivo. ¿Sabes lo que pienso, Aurelio? Que el recurso principal debería tener esta característica de tener un resumen de donde el cliente está, independientemente del step.
tener el dominio de, por ejemplo, pendiente de documentación o en análisis, ¿sabes? Para no necesitar toda la hora enfocarse en los pasos y cada componente que consume tener esa necesidad de entender si está pendiente. El cliente o pendiente de alguna análisis interna de Acredito, no sé si hace sentido.
tendrá momentos en los que tendrá un montón de cosas en paralelo, si no es posible hacer. Sí, pero al principio, ¿qué es lo más fuerte? El cliente enviar la documentación. Sí, la pendencia del cliente es la pendencia más fuerte, generalmente. como tener esta regla, este dominio al lado de la Lua Application, para poder facilitar esta exposición del estatus de la Lua Application, un estatus más macro.
Pero podemos discutir.
Creo que vale la pena comenzar a hacer un descubrimiento técnico en este punto.
Ehhh...
No sé cuánto está claro para todo el mundo aquí, pero necesitamos que esto pase al menos en la mitad de Q3. De todos los leaders de B2B, 100%. Tirando los 3% de portal. Entonces es algo que necesita andar con una cierta velocidad, el descubrimiento, el anuncio, para que prioricemos eso y hagamos los ajustes cuanto antes.
Bueno, de impacto aquí yo entendí que tenía que estar un lado de los eventos, ¿no? A gente va a poder mapear eso, los estatus. Tiene una parte de documentación ahí también que a gente usa un API link para tener, ¿no? está en el flujo correcto allí. Y también entendí que todos los líderes, una vez que entró allí para el flujo, para la replicación,
de la propia VU, esto ya automáticamente se segrega entre el curso nuevo o no. Entonces, hay que despreocuparse. Mi preocupación aquí más es el status del compañero, el evento de WebHook. Y si el documento está correcto o no, ¿cierto? Eso es. Y yo creo que ya lo conseguimos, ¿no? Porque, o sea, Ronaldo, a pesar de que tenemos un cliente de C21B ahí, ¿no?
Debe receber un montón de beats biológicos, ¿no? Debe, debe. Debe recibir, ¿no? Solo que debemos estar filtrando ahí, ¿no? Nosotros filtramos los source. Eso es, entonces eso es un buen punto ahí, porque así... Mucho más rápido si hiciéramos los ajustes de las integraciones de ahí.
y ahí ya conseguimos robotar el 1% o 2% de B2B para ver si el flujo de IPA y eventos de vosotros está funcionando correctamente. Perfecto, ahí hace sentido, Leo, priorizar una cuestión de siempre fornecer link para envío de documento que a gente implementar este upload.
en aquella nueva, en aquel app público que usted está queriendo que revine y todo, usted ya hace sentido y fica más... Porque si las cosas evolucionan de ese lado, automáticamente el link sigue ese flujo correcto y no necesitamos re-implementarlo. Pero aquí es una discusión más de negocio que de producto. Necesitamos que el equipo de parcerías entienda que es una mudanza de proceso que es necesaria.
y que ellos tienen que comenzar a conversar con sus compañeros para hacer esto. Pero creo que antes de hacer como producto, hay que tener ese convencimiento. Incluso porque este es un volumen tan bajo, tal vez no migremos por culpa del partner este año. Porque hasta convencer a todo el mundo, a las personas a comenzar a hacer de verdad,
Yo creo que no conseguiremos eso en seis meses, dado cuánto tiempo... No pondría el foco en este punto, no debería poner el foco en este 3% principal. Con mucho esfuerzo, 100% en el B2B API, lo que viene en B2B API, ¿ok? Está de acuerdo. Y ahí vamos a ver estas dinámicas con el equipo de parcerías, pasando este contexto nuevo.
¡Gracias!
¡Gracias por ver el vídeo! León, creo que vale revisar lo que tienes de Backlog y B2B hasta el final del año. Porque si hay algo que se conecte a la estera antigua, todo lo que estás haciendo puede ser dejado fuera. Entonces, hay un momento, tal vez, para revivir lo que ustedes han priorizado, que tiene una dependencia con la estera actual. Que tal vez deberíamos despriorizar.
en el final del año. Incluso si sobran esos 3% allí, tal vez es mejor transferir el esfuerzo para adaptar 100% a la modernización y ya ir por el camino más correcto. La API es siempre... Tenemos dos cosas, B2B y la API. Es resolver este problema del nuevo package. Es lo que teníamos planeado para ser nuestra entrega del Q3.
Durante Q3 vamos a entregar estas adaptaciones y vamos a seguir trabajando en el portal del compañero, pero más enfocado en Home. Entonces toda esta dinámica de ingresos de documentos, de mejoras que queremos hacer, es para Home, porque allí la mayoría de los negocios no están implementados en la API.
Así que aquí, en AutoEco, mi foco en mi cabeza era 100% resolver este problema para que no lleguemos al Q4 y no tengamos problemas de alcanzar esa meta.
debería comenzar a hacer un rollout agresivo de tipo 10, 20% y no solo B2B, pero así, de todos los dígitos de alto, comenzar la agresividad para el novisterio. No, debe ser una pecia de ayuda, Sinón, Paulo y Carlos, de dar un poco de nórdica si vamos a conseguir, cuál es el plazo que necesitamos para esta adaptación. Pero aquí de mi lado, esa es la mayor prioridad de back-end, es mirar hacia allá.
Entonces, ¿pueden dejar un comentario para la próxima semana para que podamos verlos?
Puede ser, sí. Hasta allí podemos hacer este mapeamiento, sí. Leo, ¿estás en nuestro alineamiento de sexta fera?
Perfecto, creo que allí es un buen momento para señalar cualquier actualización, update, desvío, es importante para mantener a todo el mundo informado. Chao. Chao.
Fechou, galera. Valeu.

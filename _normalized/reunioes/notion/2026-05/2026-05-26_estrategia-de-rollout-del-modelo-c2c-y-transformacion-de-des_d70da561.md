---
title: Estrategia de rollout del modelo C2C y transformación de desarrollo ‣
date: 2026-05-26
datetime_madrid: "2026-05-26 19:04"
datetime_brt: "2026-05-26 14:04"
source: notion-meeting-notes
notion_page_id: 36ced3be185b80868551dafed70da561
notion_url: "https://app.notion.com/p/36ced3be185b80868551dafed70da561"
series: Avulsa
type: Alinhamento
language: ES
topics: [IA & Agentes, People & Times, FinOps & Custos, Arquitetura]
people: [Thiago]
has_summary: true
has_transcript: true
transcript_words: 6057
raw: _raw/reunioes/2026-05-26_estrategia-de-rollout-del-modelo-c2c-y-transformacion-de-des/notion-d70da561.md
raw_id: reu-2026-05-26-estrategia-de-rollout-del-modelo-c2c-y-t
---

# Estrategia de rollout del modelo C2C y transformación de desarrollo ‣

## Resumo

### Estrategia de roll-out del modelo C2C
- El objetivo es acelerar el proceso de mudanza hacia una nueva forma de trabajo en desarrollo de software, basándose en el ejemplo del equipo de C2C que pasó de 0% a 85% de código generado por IA
- Meta: todos los squads operando bajo este nuevo modelo para el 1 de julio (inicio de Q3), donde los desarrolladores orquestarán agentes en lugar de escribir código directamente
- Se ha creado un starter kit que los equipos podrán adaptar a sus casos específicos
- Cada squad tendrá uno o dos embajadores para facilitar el proceso
- Junio será el mes de transición, con cuatro semanas para que los equipos adapten el modelo a sus necesidades
### Comunicación y coordinación
- Presentación en el comité del miércoles a cargo de Aurelio, Thiago y Analu
- El enfoque inmediato estará estrictamente en ingeniería para no crear distracciones
- Diseño y producto trabajarán en paralelo sin mezclar comunicaciones con los desarrolladores
- [ ] Sesión con embajadores el viernes - participación crítica para dar soporte a los equipos
### Trabajo en paralelo: Design
- El nuevo Design System se lanzará oficialmente en el próximo All Hands
- El equipo de diseño ya está usando el nuevo Design System y explorando integración con MCP
- Todas las nuevas experiencias diseñadas a partir del 1 de junio usarán el nuevo Design System
- Se trabajará el código legado del front-end más adelante
- El equipo está probando orgánicamente la nueva forma de trabajo con ingeniería
### Trabajo en paralelo: Producto
- El trabajo de producto se adaptará orgánicamente a medida que Harness se multiplica para todos
- Se están refinando los modos de trabajo, discursos, artefactos, etc.
- La comunicación oficial y "virada" se hará más adelante, de forma menos disruptiva
### Gestión de tokens y licencias Claude
- Primera reacción común de los managers: preocupación por límites de tokens
- El equipo C2C fue movido a licencias Max para el experimento
- Análisis sugiere que usar API directa de Claude Enterprise podría ser \~40% más barato que las licencias de \$100/mes en escenarios de alto consumo
- [ ] Proponer plan de asignación de tokens vía asíncrono
- Estrategia propuesta:
	- Todos parten con Plan Pro
	- Extra budget de tokens por squad (ej: \$60 adicionales/mes por squad)
	- Casos excepcionales pueden migrar a Plan Max con criterios claros y transparentes
	- Posibilidad de agregar \$10-20 extra por desarrollador inicialmente para capturar métricas
- El consumo extra permite monitorear tokens, modelos usados y identificar quién alcanza límites
- Crear cierta escasez inicialmente para incentivar uso eficiente
- Posibilidad de asignar budget extra por persona sin que lo sepan (como en el hackathon)
### Automatización de code review y deployment
- Aurelio implementó agentes que hacen revisión automática de PRs en varios repositorios, con aprobaciones, rechazos y comentarios
- La calidad del code review automático es superior a la revisión manual
- Próxima etapa: merge automático de PRs
- Preocupación por incidentes recientes causados por falta de PR adecuados
- Se está trabajando con Rafael en garantizar que el núcleo controle la producción adecuadamente
- Relacionado con métricas DORA - actualmente hay inmadurez en detectar problemas rápidamente
### Productividad y backlog
- Si se hace bien, en 2-3 meses la productividad de los squads se multiplicará por 2 o 3
- El throughput y capacidad aumentarán significativamente
- Esto requerirá mayor esfuerzo de priorización por parte de producto y áreas de negocio
- Importante que todo el proceso use IA de punta a punta: PM construyendo historias, design prototipando, dev consumiendo, etc.
### Métricas y medición
- Actualmente hay dos grupos: squads con alto porcentaje de código asistido por IA vs. squads con solo 10-20%
- Los equipos con bajo porcentaje necesitarán mucho soporte de OPAP y embajadores
- Necesidad de mejorar métricas para tener certeza de que los equipos están midiendo correctamente el uso de IA
- Importante identificar quiénes están usando mejor para convertirlos en multiplicadores
### Dependencias entre equipos y coordinación
- Múltiples equipos trabajando en paralelo con overlaps y dependencias fuertes: AI Factory Back Office, nueva arquitectura, Portal de Operaciones, etc.
- [ ] In-person el lunes 8 de junio (10am-2pm) para discutir dependencias entre equipos
- Karol Monden y María Moreira organizando la agenda con lista de temas y conexiones
- Objetivo: reuniones enfocadas con 5-7 personas para tomar decisiones, evitar reuniones grandes con inercia
- Muchos agentes de AI Factory están construyendo sobre legado y necesitarán ajustes para funcionar en nueva estructura
- Necesidad de clarificar responsabilidades de componentes en la modernización
- [ ] Aurelio, Gabi Massucci y equipo de BackOffice a alinearse antes del in-person para dar contexto
### Escalabilidad y resiliencia de agentes
- Preocupación sobre si la modernización permitirá escalar agentes adecuadamente
- Comenzando discusiones sobre escalabilidad: fallback, resiliencia, pruebas de carga
- El flujo de back-office es crítico - debe ser extremadamente resiliente porque puede impedir una venta
- Dani liderando estas discusiones
### Plataforma de gestión de agentes
- Masuki creó un inventario de agentes (en producción, staging, desarrollo) como primer paso
- Necesidad de evolucionar a una plataforma completa de monitoreo y gestión
- Dos aspectos clave:
	1. **Catálogo de agentes**: Damaris lo revisará, posible integración en Developer Hub
	2. **Manutención y sustentación**: Portal de Operaciones podría tener papel importante, con personas responsables monitoreando performance y haciendo correcciones
- El Portal de Operaciones debe ser un framework que cuide autenticación IAM, logs, eventos, permitiendo a cada equipo construir su interfaz de administración
- Directriz: todo lo que se construya en términos de administración de agentes debe estar centralizado en Portal de Operaciones
- MLE está alineado con esto
### PI Planning Q3
- Se replicará el mecanismo de PI Planning con aprendizajes de la primera vez
- Cambios: participación de devs no será obligatoria, cada grupo escogerá quiénes participan
- Se insertará AI Factory en la pipeline (no estaba en primera versión)
- Se usará mucho más IA que en la primera PI Planning (Cloud no existía antes)
- [ ] PI Planning Q3 el 25 de junio (online)
- PPMA enviará instrucciones, habrá reuniones previas y pre-work
### Otros temas
- [ ] Comenzar piloto de "Credit As World Model" la próxima semana
- [ ] Aurelio tiene reunión con equipo de Cataleo el lunes para conversación cultural sobre importancia del trabajo
- Thiago comenzó experimentos de automatización de PIX/OPEX, similar a Harness
- Próximo paso: automatizar completamente quitando al humano del proceso
- Interés en hacer prueba con cuenta API para experimento localizado de automatización
- Arquitectura necesita dar respuesta desde el diseño para necesidades de gestión de agentes
- Preocupación sobre arquitectura en capas: front-end independiente de back-end, dónde viven reglas de negocio

## Transcrição

Inclusive podemos hacer transcripts de Gemini de alguna persona, más transcripts de Notion de MEO, más transcripts de Granola de Marcos, más Notes Sentido, 5 transcripts de la misma reunión. Bueno, son comentarios, son temas de detalle, disculpen. para garantizar que estamos haciendo… Buen punto, Ricardo, buen punto. Ok, primero punto, estrategia de roll-out del modelo C2C.
Bueno, comentamos sobre eso en el pasado comité de ingeniería. Eso para dar contextos a todos vosotros. La idea es que queremos acelerar el proceso de mudanza, la forma de trabajar, de desenvolvimiento del software, porque primero ya tenemos un ejemplo claro de qué es lo que queremos hacer, cuál es el modelo de referencia.
o que el team de C2C esté desenvolviendo en los últimos meses, que básicamente les mudaron del 0% code AI generated. a 85% code AI generated, haciendo uso de 10, 12 artefactos. que ejecutan tareas a lo largo del ciclo de desenvolvimiento de software. Como punto de partida, un sistema que puede ser
y útil para cualquier otro squad, tal vez no exactamente ese, más como punto de partida puede valer, no tengo idea, eh. Y partiendo de eso, también la necesidad de devolver más rápido porque... Es probablemente área de AI Factory, donde si comparamos con un mercado, si miramos, si oíamos externamente no estamos tan avanzados comparativamente con otras compañías tecnológicas, startups, etc.
como punto de partida o starter kit fue criado por los squads de C2C, que todos los times van a tener uno o dos embasadores. para facilitar el proceso. La idea es que a 1 de julio, comienzo de Q3, todos los squads puedan estar rodando en esta nueva forma de trabajar, que básicamente
sería no escribir código directamente de lo humano, puede ser de forma excepcional, en general, no escribir código, más orquestar a dientes. Ese es un poco el contexto para las personas que no comité la semana pasada en Linería. Entiendo que Marcos… No sé, alguna otra cosa. Algunos temas que querían comentar.
Sí, creo que tuvimos una serie de conversaciones desde la sexta, ayer también hablamos con Aurelio y también cambiamos algunas tareas en paralelo. Y hablé con usted también esta mañana. Llegamos a un material simple, donde hay 3 o 4 slides con un enfoque estricto en ingeniería. Este es el enfoque que vamos a dar en la cuarta fecha. Y yo entiendo que quien va a hacer la presentación aquí...
Es Aurelio, Thiago y Analu, eso es lo que decidimos, ¿sabes? Los tres van a poner el tema en la cuarta. Y si estoy equivocado aquí, me corrijan, ¿vale? Me estoy recordando de las tareas que hablamos. Y los temas que discutimos, alineándonos y convergiendo, que son diseño y producto, estamos tocando en paralelo, para no crear una distracción.
o desafío de mudar la forma de trabajar de todos los desenvolvedores, de todos los squads en las próximas cuatro semanas es grande, ¿no? Vamos a enfocar solo en eso, vamos a enfocar a parte de la esfera completa que tiene que ver con lo desenvolvedor para garantir
que damos soporte, que OPAP y los envasadores están funcionando bien y que podemos comenzar el mes de julio con prácticamente todos los squads mudando esa nueva forma de trabajar. Vamos a enfocar en eso. En paralelo, Optime de Design puede seguir trabajando en esa idea de crear OMSP para poder conectar Figma con Cloud Code.
inclusive comentar, hacer testes, etcétera. Lo que uno quería era mezclar eso con la comunicación de los desenvolvedores porque, inclusive, algunos pueden ficar más nerviosos viendo que los designers van a hacer código. No eso, ahora mismo, o foco, no mes de junio, no mes de julio, en el ciclo de software development. Paralelo, vamos avanzando con design, con producto. Eventualmente, en agosto, en septiembre.
que debemos hacer a estera entera, como os he avisado, completa.
Ricardo, queremos lanzar oficialmente el nuevo Design System en el próximo All Hands, así que en In-Person yo ya quería dar un toque, estoy viendo si puedo organizarlo, pero en el próximo All Hands, con certeza, y yo creo que es un buen momento para que hagamos esta comunicación sobre cómo vemos el futuro del trabajo del Design en este sentido de objetivo, en donde queremos llegar.
Así que creo que esta pausa será saludable, incluso porque nos faltan algunas cosas para refinar en Design System, todavía tenemos ajustes que hacer, no podemos comenzar a usar todo el mundo ahora. Pero compartiendo con todo el mundo aquí, dentro del equipo de diseño, yo ya pedí para el personal usar el nuevo Design System, incluso si faltan algunos refinamientos, yo ya pedí para que ellos comiencen a entender cómo sería esta integración con MCP.
Dentro de los mismos equipos donde ellos están, conversar con los DEVs y entender cómo debería suceder esta intercambio. Y mi equipo ya está orientado a toda la nueva jornada, la nueva experiencia que vamos a diseñar a partir del 1º de junio ya va en el nuevo Design System.
para que ya comencemos a trabajar en este nuevo formato y comencemos a intentar entender, esquematizar en los propios spreadsheets la mejor forma de trabajar, conforme vamos mejorando también y cambiando, en realidad, la forma de trabajar en la ingeniería.
Entonces, el equipo de diseño ya está con este direccional. y después debemos conversar cómo trabajamos el código legado del front-end. Creo que es una conversación para tener más adelante, crear este roadmap de trabajar el código legado. Y dentro del equipo de diseño vamos a trabajar el legado del Figma también poco a poco.
Entonces está todo el mundo instruido a, cuando sobrar un tiempo, ir trabajando el legado de los componentes dentro del Figma en las jornadas antiguas. Entonces creo que mi equipo ya está bien instruido. en esa forma de trabajar, yo ya estoy provocando a ellos para hacer estos testes y yo creo que solo los diseñadores estén con ese racional, ellos ya van a provocar a la ingeniería también a testar al lado de ellos y ya vamos a...
orgánicamente ver esta troca acontecendo con esta mudanza de trabajo en Ingeniería.
El mío iba a hablar un poco más de detalle de mañana, pero creo que no necesito, podemos pular.
Me levanté para decir algo muy parecido a lo que Carol trajo, pero para el producto. Creo que hay esta cuestión de que orgánicamente el trabajo del producto se adapta a la situación. Incluso por cuenta de que Harness está siendo multiplicado para todos. Entonces, creo que oficialmente vamos a dirigirnos más adelante a hacer las comunicaciones y la virada,
En ese tiempo, trabajamos para refinar el modo de trabajo del producto. Hicimos un discurso más temprano sobre esto. Trabajamos las esquinas, los artefactos, etc. Y en el momento oportuno, que yo concuerdo en separar las comunicaciones, entonces hacemos la virada y creo que es algo más natural y menos disruptivo en el mal sentido.
Mi comentario es solo un tren que estoy percibiendo aquí, que creo que tenemos que mirar con atención, que es trabajar en camadas. Estamos hablando de tener una camada de front-end lo más independiente posible del back-end, para que estas cosas puedan ser...
streamlined en el proceso, y hay unos detalles importantes sobre dónde moran las regras de negocio, etc., que vamos a necesitar coordinarnos bien para hacer. Eso funcionará, pero es solo un pensamiento que pasó aquí por mi cabeza. Si, el mes de junio es el mes para hacer la transición, la transición actual al modelo nuevo.
Son cuatro semanas que los teams van a tener que, tomando como punto de partida o starter kit, traer eso para, o caso concreto, que le están traballando, tal vez crear nuevos artefactos, mudar, o que tenga que acontecer en cada caso. Perfecto. Y el otro punto táctico que Sonny pidió para que nos lo recordemos aquí en la sexta fecha, va a tener una reunión con los embajadores allí, entonces él pidió que todos nosotros aquí reforzáramos la importancia de la participación aquí.
Sí, eso es muy importante porque hoy hay dos números, dos squads. Tenemos muchos squads que ya tienen un porcentaje de código asistido. en la AI alto, más aún tenemos bastantes escuadros a niveles de 10%, 15% o 20% pequeños. Esos teams van a necesitar soporte. OPAP y los embasadores.
Yo creo que va a ser muy importante y, por tanto, es muy importante que ellos puedan participar en la sesión de esta sexta, yo creo.
Voy a pasar rápido, porque creo que hay un punto en el que necesitamos evolucionar mucho la métrica y tener certeza de que estos equipos realmente están midiendo cuánto aire están usando. Tengo algunas dudas si de repente estamos subiendo... Sí, no es tan importante para esto en concreto. Era más una forma de tener una primera oleada. Tal vez algunos datos no están errados.
Pero sí, tenemos que trabajar en ir mejorando esas métricas.
es cierto, porque hay gente, si hacemos esto bien, en los próximos 2-3 meses la productividad de dos escuadros se va a multiplicar. por 2 o por 3. Al mismo tiempo no vamos a reducir el tamaño de los squads entre 2 y entre 3. Como vosotros sabéis, vas a tener una reducción progresiva a lo modo A, no más.
Con lo cual, el throughput va a aumentar, la capacidad de los squads va a aumentar y, por tanto, es importante que el backlog pueda también evoluir con... Con esa misma dinámica, esto va a requerir un esfuerzo mayor de priorización. por parte del producto, por parte también de las áreas de negocio. Ese es un punto bien relevante, sí.
hasta el interior, creo que necesitamos garantizar que desde la punta a la punta en el proceso todos estemos utilizando IA, o sea, yo tengo el PM construyendo las historias de iniciativa usando Cloud para acelerar, yo tengo el design prototipando de forma rápida el proceso, yo tengo el Dev consumiendo el...
Tengo un poco de relación con Aurelia. ¿Puedo atropellar? Un punto de preocupación que yo estaba aquí, inclusive por dos incidentes recientes que tuvimos por falta de PR. o por la forma en que hacemos PR hoy en día en Acreditas, que es la prueba para mí y la gente la aprueba y nadie hace el PR, ¿verdad? Estaba pensando un poco sobre eso. Ahora, Aurelio, quiero saber cómo estás haciendo, porque sé que tienes algunos...
agentes que hacen estas análisis de PR. Entonces, ¿estás discutiendo con la Fundación de que tal vez podamos hacer este proceso un poco automatizado? Mi miedo es eso, escalar cada vez más, la gente subiendo cosas para la producción sin verificar correctamente.
en general. Entonces, lo que he hecho es que he colocado algunos agentes para hacer revisión de varios repositorios automáticamente y él aprueba y rechaza PX, con comentarios, sugerencias y demás. Aún es un teste, pero acaba que la calidad del code review que él hace acaba siendo superior, inclusive, a lo que yo haría.
y estoy probando los PRs automáticamente que van a la producción. Una próxima etapa aquí es hacer que estos PRs sean mergeados automáticamente. para poder dar vazón, porque hay un problema de que debe mandar para el stage, tiene que testar manualmente, hay que hacer un merge, acompañar el datadog para ver si la aplicación en progresivo se rompió. Entonces, el punto que estoy viendo, principalmente con Rafa en Faldech, Rafael, es cómo garantizamos que el núcleo
controlando la producción. Todavía estamos diseñando, pero traemos más detalles a medida que avanzamos en este asunto. Eso habla mucho de una de las métricas de Dora. y todo eso, creo que hace todo sentido. Nosotros todavía somos muy inmaturos en este sentido. A veces demoramos mucho para encontrar un problema. Entonces, en este escenario de que nos devolvamos, automáticamente creo que va a ser importante.
El otro punto, solo para compartir, desde la semana pasada ya comencé a dar spoilers del tema para los managers, hoy tuve reunión con el príncipe, los managers o algunas personas que reportan para mí. Ya traje este tema, lo estoy preparando para la agenda de mañana también, y nosotros leíamos el nombre de los embajadores. Y un punto que es más común, creo, de cuestionamiento es la cuestión de los tokens, que creo que también lo dijo Thiago.
La primera reacción de ellos fue, bueno, ¿y los tokens? ¿Van a acabar? ¿Qué vamos a hacer? ¿Nuestra estrategia de qué vamos a usar como herramienta va a cambiar? ¿Va a mantenerse la misma? No sé si llegamos a debatir esto la semana pasada en persona, no conseguí estar en la agenda toda.
No llegamos a debatir y lo traje aquí porque creo que es un tema importante. ¿Por qué les ven trabajando de esa forma las últimas semanas? ¿En qué medida les se vieron problemas de límite de tokens? ¿Con qué frecuencia? como fueron resolviendo, etcétera, debería ser el primer punto a hallar. Para eso hicimos el experimento con el equipo de C2C. Aumentamos la licencia de todo el mundo para Max.
No es un buen parámetro con la mayoría. ¿Podemos oír cuál fue el consumo de alguna manera? No conseguimos por causa de la limitación del plan que tenemos. ¿Qué hice aquí para tener una visión? Usé algunos datos del racatón de datos. para que podamos entender un poco cuál sería el escenario. Y ahí Claude trajo algunas análisis muy interesantes, que después puedo compartir en la asíncrona.
de que dado el volumen de consumo, la cantidad de devs, y siendo un escenario atípico, que es un escenario que está todo el mundo ahí focado y codando... 8 horas por día, 9 horas por día y con un consumo mucho mayor que la media, y ahí considerando un perfil medio, él trajo que muy probablemente
es contratar el uso de la API directa de Cloud en el plano Enterprise para Dev, y en vez de los 100 dólares mensuales, podría ser más barato. Si no me equivoco, en un 40% frente al consumo que tuvimos, por ejemplo, en el Rakatón. Es una análisis que no sé cuánto puedo confiar en ella, siendo muy transparente. Necesito hacer un poco de simulación. Pero creo que hay una estatística interesante aquí. Minimamente.
Minimamente, si moviéramos a todo el mundo en la cadera de desarrollador para... para la licencia de 100 dólares serían alrededor de unos 15.000 dólares que tendríamos. No, podríamos hacer eso, pero yo creo que para comenzar, primero vamos a tener un poco de escasez, crear un poco de escasez.
para que las personas necesiten precisamente la creatividad para hacer un mejor uso de los toques. Si tenemos vaga libre, que se dice en español, necesitamos todos los toques, no vamos a hacer un uso eficiente de ellos. Al mismo tiempo, he oído que para las primeras semanas va a ser buen tener algún báncer. Ya vosotros llegáis al límite y tenéis que esperar un día o una semana.
Vamos a pensar sobre eso, una posibilidad podría ser asignar un extra budget de tokens por squad. Si típicamente en cada squad vamos a tener 2-3 desenvolvedores, que son 3 licencias por 20 dólares, son 60 dólares. tal vez podamos asignar un extravalle de otros 60 dólares por mes por squad, ¿no?
para que también los squads trabajen juntos, sean optimizados y puedan ser extensos y hacer un uso eficiente de él. Y con un modelo de ese tipo podemos ir viendo. como de restrictivo o modelo que tenemos ahora y si te ha sentido mudar los desenvolvedores para o plano Dumax o no.
Pensemos sobre algún plan de ese tipo, si vosotros concordáis.
batiendo en un límite, y yo creo que dependiendo de lo que la persona está entregando, si podemos acompañarlo, podemos migrar a un plano máximo para la persona, en mi opinión. Porque 100 dólares no es nada en términos de productividad. Porque yo estoy un poco más de un mes con Max,
Estoy intentando todos los días explotar la cantidad de retoques. No exploto ni diario ni semanal. Está muy difícil explotar. por 600 reais por mes, para analizar el costo, 600, 700 reais, no sé, 100 dólares, es muy poco, entonces tenemos que ver que...
Intentar optimizar demasiado, no vale la pena, porque voy a gastar ese esfuerzo. Por eso creo que algunas personas podemos acompañar el curso y tal vez podamos liberar a alguna. Siempre va a haber algunas personas, no se puede liberar a todo el mundo.
Es un tema de hacer el proceso criando los incentivos adecuados y gerenciando bien los casos de las personas. Yo concuerdo que podemos tener algunas personas que en particular puedan mudar el plano MAX, que también se puede mudar de MES a MES, no es definitivo.
dependiendo de la situación, dependiendo de si vos estás trabajando en un team como de repente Cartado Crédito, que tiene unos deadlines muy fuertes, muy estratégicos, etc. A mí la única preocupación es que para hacer eso tenemos que tener criterios claros. Porque si cualquier desenvolupador pregunta ¿por qué esa otra persona tiene un plano más y yo tengo un plano pro?
Tenemos que tener una respuesta, tenemos que poder explicar los criterios ahora mismo, son estos, de acuerdo con esos criterios, esas personas van a tener un plano más y otras personas aún no. Pero, de nuevo, pensemos rápidamente en un modelo en el que todo el mundo parte con Plano Pro. Tenemos un extra budget por Squads.
Tenemos casos de Cepsao en los que podemos mudar a plano max con una serie de criterios que sean claros y transparentes y armar un poco modelo que también podemos evoluir a longo de junio, precisamente a mes de junio, para comenzar a testar estos límites.
y el modelo de asignación de toques también. Podemos tanto hacer la mudanza del plan, que sería llevar a estas personas al ProMax, como también puedo poner un budget extra para cada persona. Y conseguimos hasta citar eso por padrón y sin la persona saberlo.
que es lo que hicimos, por ejemplo, en el hackathon. Todo el mundo ganó un budget extra para usarlo, y fue como conseguimos calcular y tener métricas en relación al hackathon. Entonces, antes de que la persona pule al máximo, por ejemplo, podríamos doblar su valor. Entonces, ponemos un extra de 20 dólares.
A partir del momento que colocamos un extra, cada vez que aciona el consumo extra, podemos capturar datos del clock. que es lo que no podemos hacer con la licencia padrón hoy. Todo lo que es consumido en el consumo extra, podemos monitorearlo. Imagínate que tengo 150 DEVs utilizándolo.
podemos saber cuántos tokens están usando, cuáles son los modelos, podemos saber todo este tipo de información y podemos saber quién está bajando estos límites varias veces por día. o mensualmente, etc. Entonces, empezamos a tener métricas, por ejemplo, para poder tomar este tipo de decisión consciente que Orelio trajo. Dijo, hay 10, 20 personas aquí que hacen total sentido.
vamos a tener una licencia máxima. Voy a hablar con un equipo de software development para que propongamos un plan. tal vez comencemos allí con 10 dólares más para todo el mundo para capturar este tipo de información. Y a finales de junio, sabemos quiénes son las personas que a primeros de julio deberían comenzar con una licencia extra.
con una licencia Pro Max, ¿no es alguna cosa así?
Lanzamos esta propuesta en un asíncrono, ¿está bien? Aquí, pues, con ellos. OK. Y ahora.
Tal vez estoy dando un paso a más aquí, pero es solo para conectar con un asunto que he empezado a puxar aquí en Catelló. Tuve un discurso con Aurelio la semana pasada y algunos de ustedes también sobre eso. Hoy estamos haciendo algunos primeros experimentos de automatización de PIX, de ÓPEX.
Más o menos en la línea de Harneston, hacer la misma cosa para automatizar el proceso. El próximo paso es dejar automático, quitar al ser humano de la punta del... de la lanza allí, porque él está hoy en su máquina rodando un robot. Para eso, uno de los bloques es no tener una cuenta de API.
Y me pareció muy interesante tu dato, que yo no tenía esa visibilidad, pensaba que iba a costar más, quería profundizar con ti para ver si conseguimos algún experimento más localizado. para ver qué sucede si automatizamos una esfera. Sí, podemos hacer un test de ese tipo para testar, medir, aprender, dependiendo de los resultados, decidir si...
tendemos o no para otros casos de desautomatizar. Entiendo que os está hablando de automatizado, de fixes, de bugs, de... Tenemos un... pipeline, un backlog a longo, ¿no? Exacto. Ojo, el ticket llega, el programador va allá y cola el ticket y el robo roda.
Vamos a testear y ver los resultados, ¿de acuerdo? Más o menos, empezamos este tema. porque creo que es importante entender no solo a quien está siendo perjudicado por la falta de límites, sino también ver a quien está usando mejor y tener a estas personas como...
nuevos multiplicadores, como personas que entendemos que están más cercanas a nuestro modo de trabajar y tal. Así que quería, si es posible, hablar de cómo es que yo pongo esto en los... en los equipos que yo ya tengo, y tengo un interés particular por los equipos de KTLEO. Después si tenemos tiempo podemos hablar un poco más sobre este asunto.
que creo que tiene una cuestión de significación, de resignificación de su trabajo, de conectarlos con una entrega de valor, que yo creo que el uso de aire tiene un potencial muy grande de que nosotros... para ayudar a conectar, así que quería intentar estas dos cosas. Especialmente en el equipo de Cataleón, por esta cuestión más humana envolvida, pero también para los equipos de plataforma que estamos haciendo la nueva arquitectura.
Sí, por eso pienso que lo mejor es comenzar con ese extra budget que podemos comunicar al front. Todos los squads, aparte de las licencias pro de las personas, van a tener un extra budget. cómo va a hacer para cuando los límites son básicos. Con eso podemos ir midiendo, podemos ir viendo también o input. Dos envasadores puede ser interesante para recabar feedback de todos los times, de cómo están progresando.
a lo largo de junio, etcétera. Sobre el tópico de Cataleo, concuerdo, de facto he tenido un asesao con el tiempo de Cataleo, la próxima segunda. para tener una conversación cultural, tratar de transmitir la importancia del trabajo que están haciendo, cómo es crítico para la operación y cómo hay que evolucionar en la mudanza que estamos haciendo.
Ok, perfecto. Tal vez para dar un contexto, Marcos, en Person pasado, en varias conversas más particularmente, En la conversación que usted tuvo con el equipo de iFactory Backoffice, con María Moreira y el equipo, es bastante evidente que tenemos ahora varios equipos trabajando en paralelo con overlaps y dependencias fuertes.
Probablemente, el centro de eso es el Factory Back Office, porque ahí le están desenvolviendo agentes que conectan con funcionalidades que tenemos previstas para los componentes de la nueva arquitectura. más también crean dependencias con OTIME, DEIA y Factory de Sales, más también tenemos el desenvolvimiento del portal de Operazones que te da dependencia también con la nueva arquitectura.
Tenemos como 4 o 5 ámbitos, Factory, Modernización de la Arquitectura, Portal de Operaciones, etcétera, que tienen unas dependencias muy fuertes. La idea era aprovechar el próximo In-Person, la mañana segunda, para juntar esos times. de tener una ayenda bien pretaballada de cuáles son esos puntos de overlap o de dependencias, de tener conversas enfocadas en eso para tratar de...
tomar decisiones, ¿no? Esa es un poco la idea, ¿no? Entiendo que... Gabi o Karol o no sé quién está coordinando con María Moreira para tratar de coordinar un poco esa yenda, ¿no, Marcos? Sí, es el equipo de PPMA, es la Karol Monden que está organizando con Amarillo. La segunda de la tarde, día 8, vamos a hacer una agenda, entonces a las 10 de la mañana.
hasta las 2 de la tarde, las 3 más las 3 va a comenzar un hackathon, y ahí nosotros hicimos una primera... una primera lista de temas que tienen conexión con los otros. Voy a dar un ejemplo aquí. En la AI Factory de Bekossi, hay una serie de temas que tienen conexión con el portal de operación y con la modernización de AutoAppet.
Así que María y Karol hicieron una primera lista que me mandaron, creo que ayer o hoy, y quiero mandarles también exactamente esta lista de lo que fue una broma para que puedan decir si faltan cosas, si hay temas que no hacen sentido, incluso para que les ayuden también.
a formatar cuáles son los grupos que vamos a discutir en la segunda fera. Pero el objetivo es este, es hacer una discusión en la segunda fera, en el 10º andar, en la sala del Soso, para que podamos hacer esa discusión. Sí, eso último comentario Aurelio antes de eso, he ocho que si hacemos Ben, puede ser Ben útil para colapsar conversas que pueden estar aconteciendo en paralelo.
Pero el objetivo es hacer conversaciones eficientes. Vamos a tratar de evitar tener reuniones de 20 personas, porque los temas conectan varios teams, entonces hay inercia. Puede ser tener reuniones muy grandes con muchas personas. No, el objetivo es que tengamos las personas ciertas, 5, 6, 7, para poder tener una conversación enfocada y tomar decisiones.
Es un poco objetivo. O pretrabajo de todos vosotros en identificar esos puntos de overlap o dependencia, etcétera. preparar un poco a conversar para hacerse sano en persona es importante.
Porque muchos de los agentes que ellos están creando están construyendo encima del legado. Ellos van a necesitar consumir cosas encima del nuevo. Entonces no es plume play, lo que yo hice aquí va a estar funcionando en la nueva estructura. Entonces yo me he aproximado allí para traer esos puntos de...
de atención que vamos a necesitar, de cierta manera, rehacer, no rehacer el proceso entero, pero que voy a necesitar de algunos ajustes y algunos puntos de lo que estamos haciendo para funcionar dentro de una nueva estructura. Es importante tener esta visibilidad porque si no, llegamos allí en la frente y simplemente corremos el riesgo de tener que dejar todo fuera a veces.
y resolverlo. Y que en algunas conversaciones también está teniendo un poco de dificultad, a veces en los overlaps, dentro de la propia... la propia discusión de la modernización. ¿Cuál es el contexto? ¿Quién va a ser el responsable? ¿Cuál es la responsabilidad de ese componente? Tal vez para esta reunión también sería súper interesante...
tener muy claras esas definiciones para ayudar a ella en la fábrica a entender cuáles son los overlaps. Ella se quedó con un poco de duda en algunos componentes, yo estaba tratando de ayudarla con un poco del contexto que yo tengo, pero yo creo que esto va a ser más cómodo.
Aurelio Massé, Gabi Massucci.
de BackOffice para yo explicar allí y dónde que a gente va a tener de ajuste, hasta para dar visibilidad, para llegar, por ejemplo, a la reunión que a gente va a envolver para dar todo. y un poco de contexto, no quedarse totalmente perdido sobre cómo las cosas se conectan.
al cruzar los roadmaps y empezar a depender de los agentes, si nosotros tendríamos como jugar una parte considerable de nuestros líderes para... por parte del agente de Bekox. Entendí que esta preocupación existe de ambos lados y que aún no están mirando la escalabilidad. Están mirando cómo resolver el problema en un primer momento.
Creo que es importante crear estas expectativas y el cuanto antes. Ese es un buen punto. Comenzamos la discusión en persona, mirando para la habilidad de Alper. de IA Factory. Entonces, Dani está encabezando esta discusión, inclusive, debemos poner un monográfico ahí en InPerson, tal vez, la semana que viene, para que discutamos estos temas. Entonces, estamos discutiendo fallback, resiliencia, prueba de carga,
una serie de cosas que vamos a hacer para garantizar que estas cosas escalen. Inclusive, estábamos hablando de que, probablemente, el flujo de back-office será lo más importante de ser extremadamente resiliente. porque de hecho va a impedir una venda. Entonces allí no puedo hacer una análisis de documento, alguna toma de decisión, etc.
Pero estamos hablando sobre esto, estamos comenzando a aprofundar este tema. Un tema que yo creo que tenemos que comenzar a hablar es la creación de esa plataforma que necesitamos tener. para poder monitorear y gerenciar a todos sus hayentes. Ahora mismo, primero que tenemos hoy un inventario que creó Masuki.
que es un buen primero paso, tener un inventario de todos los agentes que han producido en staging, en desenvolvimiento, etc. que hasta ahora no teníamos. Tenemos una primera visión, pero es una visión un poco manual. Necesitamos evoluir eso a una plataforma.
para tenerse avisado de nada, entonces eso comienza a conectar de alguna forma con el portal de operaciones, porque el portal de operaciones es de la frente. va a ser principalmente una plataforma de monitoreamiento y estado de oyentes. Conecta también, como integramos eso, una nueva arquitectura.
Y lo ha hecho, que de nuevo conecta con varias cosas al mismo tiempo, que no es urgente porque no estamos ahí ahínda. Más vamos a estar en los próximos meses, no deberíamos comenzar a hablar sobre eso también.
Só ia comentar que isso tá diretamente relacionado com a reunião que a gente teve no Emperson, né, Ricardo, com relação a gente ter toda essa gestão, essa stack, né, de IA que va a estar encima de la plataforma de herramienta que tenemos aquí, que es el Cloudflare. Entonces todo esto, creo que estas iniciativas son válidas ahora, pero todo esto es lo que ya está previsto dentro de la herramienta.
Creo que tengo que dividir este tema en dos puntos. Uno es el catálogo de agentes, que para mí es mucho de lo que Masuk hizo, que incluso quedó muy bien. Parabéns, está quedando bien y listo. Parabéns a Claude. Vamos a darle créditos a la persona que merece. Fue muy bueno. Ya comenté con Mazuka que vamos a poner a Damaris para verlo, porque nosotros como AI Platform vamos a ofrecer las funciones de...
El catálogo de agentes ya lo tenemos, pero también está planeado todo lo que está aquí adentro. Estamos pensando en cómo integrarlo. Incluso estamos discutiendo si esto debería estar en el Developer Hub. que ya es donde tenemos el catálogo de aplicaciones y demás. Y otra cosa que también comenzamos a discutir en Persona, tenemos más una discusión hoy.
mirando para el futuro de la manutención y sustentación de estos agentes. Y en la manutención y sustentación de estos agentes, veo, que aún necesitamos discutir, un papel importante del portal de operaciones. Tal vez, a través del portal de operaciones, podamos tener a estos agentes, o tendremos personas que serán responsables por determinados agentes, para que puedan hacer la manutención.
de estos agentes, acompañar cómo está la performance de estos agentes dentro de la operación, corregir pequeñas cosas y errores sin ninguna necesidad de una intervención de un equipo técnico. Incluso hay algunos alertas que señalan a estas personas que necesitan llamar a alguien técnico. Tengo una duda sobre si el portal de operación es este lugar o no.
Pero creo que en un primer momento hace total sentido, pero con una discusión de futuro, de entender si vamos a evoluir de hecho el portal de operación para ser este gran hub también. de sustentación de agentes, de operación sustentando a los agentes que van a ser responsables. Esa es una discusión muy buena.
que estamos evolucionando aquí dentro de la fábrica. y que el portal de operación esté, que se precisamente hizo, ¿no? Ahora mismo no, ahora mismo precisamos, porque aún vamos a hacer PSOAs manualmente, haciendo tareas, y precisamos tener eso como punto de partida para poder desplegar.
a nueva arquitectura, mas conforme avancemos a transformarse a la presa de vendas, a la presa de colecciones, etc. vamos a tener que mudar a ese modelo. Por eso, tenemos que comenzar a construir esa visión.
Yo concuerdo plenamente con la cuestión del portal de operaciones. Incluso puse, pero de una manera muy informal, a las personas de AI Factory para saber si ya están construyendo algún tipo de interfaz de acompañamiento o de parametrización. Los agentes. Porque así, la idea del Portal de Operaciones es ser un framework, permitir que cada equipo tenga un canvas listo allí, que cuide de la autenticación en IAM, de los logs de eventos y acciones.
pero que cada uno pueda construir dentro del framework del portal de operaciones su propia interfaz de administración de su contexto. Sería una duplicación de esfuerzos si empezáramos a ver nacer estas interfaces de manera independiente. Nacer no digo, pero si ellas empezaran a evolucionar y se convirtieran en el lugar definitivo.
Yo creo que tiene una duplicación de propósito. Sí, por eso no es un tema que los escuadros de E-Factory puedan resolver. Es un tema que tenemos que resolver desde la arquitectura. La arquitectura tiene que tener una respuesta para esa necesidad. Y luego esa respuesta va a ser utilizada a través de diferentes formas, de diferentes jeitos, de las diferentes escuelas de EI Factory, otros teams que no están dentro de EI Factory, etc.
Por eso comienza a ser relevante hacer ese trabajo de arquitectura.
que todo lo que ellos construyen en términos de administración de agente, monitoreamiento y cosas así, debería ser en el portal de operación, independientemente de si es un patrón. Tiene que estar centralizado ahí. Después pensamos en cómo lo patronizamos.
Pero creo que lo importante es que tengamos visibilidad, estar centralizado en ese momento y no generar problemas. Así que, ya están orientados a hacer eso dentro del portal de operación. Este es un caso de conversación de segunda edad en persona, las conexiones entre o backlog de dos teams de portal de operaciones, las necesidades de dos teams de Squares AI Factory, clarificar.
Y MLE también está alineado con esto. Yo lo que estaba provocando a ellos era pensar si allí sería el mejor lugar, mirando para la gestión y manutención de estos agentes en el futuro. Así que ellos van junto con Affector a pensar en estos requisitos de lo que necesitan, por ejemplo, médicos, etc., para que todo esté padronizado, por el momento, dentro del...
de los portales de operaciones. Creo que es muy rápido porque vamos a replicar para el Q3 el mecanismo de PyPlaning que hicimos, pero ya con los aprendizajes que tuvimos, que no va a ser obligatorio o mandatorio la participación de todos los devs como fue, ese fue un feedback que recibimos allí.
Así que va a ser el criterio de este grupo escoger a los devs que quieran participar. Vamos a inserir en esta pipeline AI Factory. No lo inserimos en la primera versión que hicimos. Vamos a usar más IA que usamos en la primera pipeline. En la primera pipeline no existía el Cloud, así que vamos a usar mucho aquí. Hay varias etapas del proceso que vamos a hacer con IA.
Y el equipo de PPMA va a enviar las instrucciones para todo el mundo de cómo va a funcionar, pero muy seguido los aprendizajes de la primera. Debe suceder el día 25 de junio la PPMDOK3, así que será online igual que hicimos la otra. Así que vamos a hacer el mismo proceso, llamar a las reuniones previas, tendremos el pre-work y ese sería el último recado. Perfecto, perfecto. Tengo que ir a otro sitio para la próxima reunión, pero creo que cobramos bastante bien.
Y nada, cualquier otra cosa vamos comentando, también la próxima semana comenzaremos o Piloto o Creed As World Model. que va a ser también interesante, tanto desde el punto de vista técnico como desde el punto de vista de la respuesta a las personas. Y, bueno, muchos otros temas que os están liderando, ¿no? Más cualquier cosa, falamos así en el canal de Slack.
¡Gracias!
Eu vou ficar só por esse problema que a gente estava falando ali de. Não é nada, era o que eu ia comentar só é de amanhã.

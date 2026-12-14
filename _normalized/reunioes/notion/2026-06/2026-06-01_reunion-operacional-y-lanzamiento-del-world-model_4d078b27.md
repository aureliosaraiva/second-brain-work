---
title: Reunión Operacional y Lanzamiento del World Model ‣
date: 2026-06-01
datetime_madrid: "2026-06-01 13:23"
datetime_brt: "2026-06-01 08:23"
source: notion-meeting-notes
notion_page_id: 372ed3be185b8002bc1cc3304d078b27
notion_url: "https://app.notion.com/p/372ed3be185b8002bc1cc3304d078b27"
series: Avulsa
type: Alinhamento
language: ES
topics: [IA & Agentes, People & Times, Funding & Fundos, Data & CRM]
people: []
has_summary: true
has_transcript: true
transcript_words: 5117
raw: _raw/reunioes/2026-06-01_reunion-operacional-y-lanzamiento-del-world-model/notion-4d078b27.md
raw_id: reu-2026-06-01-reunion-operacional-y-lanzamiento-del-wo
---

# Reunión Operacional y Lanzamiento del World Model ‣

## Resumo

### Ítems de Acción
- [ ] Equipo de People enviará email sobre resultados de la encuesta de satisfacción del plan de salud para empleados fuera de São Paulo
- [ ] Comunicación interna sobre resultados de OAS en la intranet próximamente
- [ ] 50 liderazas participarán en piloto del World Model durante 90 días (junio-septiembre), aplicando manual de transcripciones, consolidación de documentos y conexión de datos
- [ ] Fabricio y equipo divulgarán hoy la forma de interactuar con base de datos del piloto vía Cloud con skill creada
- [ ] Liderazas del piloto deben identificar documentos relevantes para sus áreas y consolidarlos en repositorio único
- [ ] Todas las conversaciones de las 50 personas del piloto serán transcritas para documentación
### Métricas Operacionales
- Rendimiento actual en 7,5% contra meta, impactado por volumetría de ventas emitidas
- CPL mostrando estacionalidad negativa esperada para inicio de mes
- Eficiencia del embudo aún por debajo de meta semana contra semana
- Se realizó ajuste en regla de elegibles que impactó conversión comercial
- Renovación 0,4% por encima de meta en volumen de ventas, aunque con gap en ticket
- Eficiencia de IA de renovación cayó en ventas por día útil debido a problema con entregas en producción que aumentaron transferencias
- Crecimiento en penetración de venta 100% digital en contratos cerca de fin de vigencia
### Actualizaciones de People
- Encuesta enviada a empleados fuera de São Paulo sobre satisfacción con plan de salud Alice
- Principales puntos de atención identificados: coparticipación y cobertura fuera de São Paulo
- Ritual de la Estación AI realizado con casi récord de participación: 616 personas en evento orgánico no obligatorio
- Gil y Gabi (anteriormente de formación, ahora en Business Process) condujeron el chat junto con María
- Próxima comunicación sobre resultados de OAS como parte de estrategia de claridad sobre objetivos organizacionales
### Tecnología y Producto
- Nuevos modelos de Anthropic (Opus 4.8) disponibilizados vía plataforma de IA con guía de uso y recomendaciones para optimizar costos
- Finalizada actualización de dendrito (componente central de ML tradicional) en 3 días usando Cloud Code, versus 30 días anteriormente
- Test de tarjeta de crédito iniciado para clientes de auto: 88 clientes visualizaron pantalla, 84 siguieron a simulación con tarjeta de crédito
### Mercados de Capitales
- Mercados estables en última semana sin novedades macro relevantes
- Oferta de auto: más de 60 millones de distribución total firmados, incluyendo \~5 millones de mesa Nino B que permitió llamar capital de mesa Nino A y senior
- Resto de ofertas continúa en estructuración
### Data Engineering y Agentes de IA
- Discusiones sobre memoria transversal en Acreditas con Ricardo y equipo, compartiendo memoria única entre agentes
- Identificación de tres temas críticos para operación futura de sistemas agénticos:
	- Memoria transversal para todos los agentes
	- Plataforma única robusta para creación de agentes (interna y externa como Concierra, Vitrix)
	- Plataforma de monitoreo, alertamiento y supervisión de agentes operativos
- Sistemas agénticos en desarrollo por múltiples equipos esperan comenzar a operar la compañía a fin de año/inicio de 2025
### World Model: Concepto y Estrategia (Presentación Principal)
**Motivación y Problema**
- Objetivo: democratizar acceso al contexto organizacional para que todos tengan máximo contexto posible
- Problema actual: información dispersa en Slack, reuniones, dashboards, documentos, emails, y conocimiento tribal no escrito
- Consecuencias: cada líder tiene versión diferente de la realidad, decisiones con contexto parcial, conocimiento se pierde cuando personas salen, agentes no pueden tener buena performance sin contexto
- Efectos: desalineamiento, onboarding largo (meses), diagnósticos repetitivos, decisiones sin contexto completo
**Concepto del World Model**
- Basado en teoría de IA de Yann LeCun: representación interna de realidad que se actualiza continuamente
- Framework: observar realidad → representar → predecir → planear y tomar decisiones
- Transición de herramientas dispersas en silos a capa continua, homogénea y actualizada de inteligencia
- Búsqueda conversacional vs manual y parcial
- Contexto predefinido y actualizado vs análisis desde cero
- Decisiones con contexto organizacional común vs individual
- Memoria organizacional persistente e independiente de personas
**Visión: Narrativa en Tiempo Real**
- Equivalente a noticias 24x7 de lo que sucede en la empresa, total y por área
- Inputs: datos estructurados, transcriptos de reuniones, conversas de Slack, documentos, estatus operacional
- Capa de sintetización que filtra ruido y mantiene solo información relevante
- Output: narrativa preparada para gestión con trazabilidad completa a fuentes (datos, transcriptos, conversas, documentos)
**Impacto en Jerarquía Organizacional**
- Jerarquía existe por problema informacional: personas no pueden tener todo el contexto individualmente
- Al resolver problema informacional, se viabiliza estructura más flat y menos dependencias
- Permite trabajar sin necesitar capas de reporte que consolidan información paso a paso
**Arquitectura en 4 Capas**
1. **Fundación de datos**: unificación de equipos con acceso a datos brutos, datos prontos para consumo, single source of truth
2. **Documentos y conocimiento**: cómo funciona Creditas, estrategia, análisis en Google Drive, Dropbox, Confluence, Notion, monthly reports
3. **Conversaciones y comunicaciones**: reuniones síncronas, conversas de Slack, toma de decisiones, emails
4. **Capa de Reasoning/Narrativa**: integración de datos, documentos y conversas en narrativa centralizada y actualizada
**Piloto: 90 Días con 50 Liderazas**
- Periodo: in-person junio a in-person septiembre
- Participantes: 50 liderazas cubriendo funcionales, BUs, productos, programas
- Criterios de evaluación:
	- World Model permite entender realidad con fuentes correctas de información
	- Permite crear narrativa en tiempo real de lo que sucede en empresa
	- Liderazas experimentan uso del formato de trabajo
**Tres Pilares del Piloto**
1. **Transcripciones de reuniones**: todas las conversaciones de 50 personas serán transcritas (no grabadas) para documentar en lugares únicos
2. **Consolidación de documentos**: liderazas identificarán documentos relevantes, se juntarán en repositorio único con indexación y eliminación de duplicidades
3. **Conexión con datos**: integración con repositorios de información (Excel, CSV) que permiten interacción simultánea con conversas, documentos y datos
**Visión de Empresa AI First**
- Empresa AI First no puede existir sin unificación de conocimiento
- Beneficios esperados: mayor velocidad, mejor calidad de trabajo, continuidad de negocio independiente de rotación de personas
### Consideraciones Importantes
**Privacidad y Confidencialidad**
- Necesidad de cuidado con temas personales o extremadamente privados en conversaciones transcritas
- Similar al cuidado que se tiene con documentos sensibles
**Regulación y Decisiones**
- Piloto enfocado en estructuración de información, no en toma de decisión automática
- Sistema permitirá mayor trazabilidad de decisiones para responder a reguladores y ACN
- Decisiones automáticas complejas (inversión, crecimiento) tienen muchas más variables que decisiones estructuradas actuales (pricing, aprobación crédito)
**Gobernanza de Información**
- Información nace con fuente clara, importancia de trazabilidad
- Necesidad de crear pesos y ponderaciones entre diferentes tipos de fuentes (datos numéricos, presentaciones, transcripciones)
- Mapeo claro de fuentes será parte del trabajo del piloto
### Implementación Práctica
- Interacción con base de datos del piloto será vía Cloud con skill creada por equipo de Fabricio
- Divulgación de detalles concretos hoy para liderazas participantes

## Transcrição

Los vínculos son considerados contratos sin garantía. Así que intentamos ser elegibles en la participación del programa.
Vamos a acelerar, vamos a repasar el punto, por favor. de 7,5% contra la meta, muy puñado por la volumetría de vendas emitidas. En relación a la semana, vemos aquí el enriquecimiento del CPL, entonces estamos viendo... Volviendo a la seasonalidad negativa que esperábamos a principios de mes, la eficiencia del funil no ha evolucionado mucho semana contra semana, aún está bajo nuestra meta.
pero hemos conseguido aumentar aquí la cuestión de elegibles. Hicimos un ajuste a nuestra regla, pero acabó impactando un poco nuestra conversión comercial, por eso la eficiencia no subió. pero la conversión impactó no solo en los líderes que abrimos, sino también en el resto de líderes. En renovación, estamos por encima, 0,4% por encima de nuestra meta.
Todavía tenemos un gap en el ticket, pero en el volumen de ventas estamos por encima. Y en relación a la eficiencia de la IA de renovación, caímos un poco en la cantidad de ventas por día útil. Tuvimos un problema en un día... con una subida de algunas entregas en producción que acabaron descasando y aumentaron aquí los transbordos, pero en relación a eficiencia estamos viendo
es un crecimiento de la penetración de la venda 100% y A en nuestras zafras aquí en final de vigencia. Pero nosotros abordamos más con la mano.
Bueno, vamos allá, chicos. De People, hay unos mensajes que quería compartir con ustedes. Nos enviamos una pesquisa para todo el mundo que reside fuera de la ciudad de São Paulo. para preguntar sobre la satisfacción con el plan de salud. Lideranzas, aquí es importante saber que la migración, ya hace un año que nos migramos a Alice, en línea general todo caminó bien. Lo que tenemos de punto de atención es la coparticipación, que estamos mirando con ellos, y el otro punto de atención es justamente la cobertura fuera de la ciudad de São Paulo.
Así que tendremos un e-mail para ayudarnos a ser más snipers aquí en la actuación. Es solo para que sepan, para que tengan este contexto aquí, si alguien pregunta sobre el e-mail. Segundo... La semana pasada hicimos el ritual de la estación AI, llamamos a toda la tripulación para hablar sobre AI. Hay dos personas que están hoy en Business Process, que eran de la estera de formación, a Gil y a Gabi, que condujeron el chat junto con María.
Creo que el punto bueno de compartir con ustedes es que tuvimos casi un récord de participación, fueron 616 personas participando, un momento orgánico, no era obligatorio estar ahí, así que muy bueno. Y el tercer punto, en breve debemos hablar sobre el resultado de OAS, recordando que es parte de nuestra estrategia de dar entendimiento y clareza sobre los objetivos organizacionales. Queremos hablar más sobre eso.
y va a salir noticia en la intranet, contando cómo está el resultado de esto, ¿está bien? En Bullet Point son estos tres puntos aquí. Paso para Produtec. Hablando aquí de TEC, a gente disponibilizó en la última semana los nuevos modelos de Antropik vía plataforma de IA, entonces todo el mundo que usa la plataforma.
Tiene disponible ya el Opus 4.8 y afines para testes. También disponibilizamos un guía de uso con algunas recomendaciones para no gastar dinero. con problemas que no necesariamente necesitan ser resolvidos por los modelos más complejos. También finalizamos la actualización del dendrito, que es un componente central en el ML tradicional. Este es un componente muy complejo, que llevaba alrededor de 30 días para hacer la actualización.
Y llevamos 3 días usando el Cloud Code, un resultado muy interesante, fue la primera vez que usamos el Cloud Code para la actualización de este componente. Representé a Nanalu aquí, que está de férias, en relación a cartón de crédito. La última sexta fera iniciamos un test para clientes de auto, en ofrecer este producto para clientes de auto. Fueron 88 clientes que visualizaron la tela.
de los cuales 84 siguieron para la simulación también con cartón de crédito. Entonces, una adopción bien interesante, ¿está bien? Paso para Erika aquí.
Al lado de mercados, voy a ser muy rápida, mercados estables en la última semana, entonces nada para comentar de macro que sea relevante. Al lado de mercados de capitales específicamente, ofertas en andamiento, del lado de alto, la oferta de alto que hablamos de un volumen en distribución, acabamos de firmar más de 60 millones de distribución total.
por un poco menos de 5 millones de la mesa Nino B que nos permitió llamar el capital que estaba allí esperando de mesa Nino A y senior totalizando algo que va a ser 60 millones de diferencia. El resto continúa en oferta y demás operaciones en estructuración, que es lo más relevante, podemos pasar, si quieren.
O, turma, acabando aquí a mi franquinho con espárragos y faltan dos minutos, alguien que hable ahí, que si no después ya tengo que comenzar a hablar. ¿Alguna novedad de ahí? Chavo, nos habla de cómo está indo ahí el pesoal con ya Data Engineering, cómo estamos ahí creando los bancos ahí para a gente tener una buena vida ahí en el mundo postmoderno.
Siempre me pierdo aquí en la segunda pantalla del zoom. Estamos discutiendo muchas cosas. Hay muchas cosas interesantes relacionadas al tema de crear este banco de datos, esta capacidad de memoria. La semana pasada tuvimos una primera discusión sobre el tema de memoria junto con Ricardo y con el equipo. Estamos comenzando a refinar esta idea de memoria transversal.
en Acreditas, mirando nuestras principales bases de datos, mirando para contextos que son relevantes y cómo cada gente acredita. es compartir una única memoria, entonces hay muchas cosas interesantes sucediendo sobre eso. Comenzando estas discusiones de memoria, que va a ser un tema súper importante para el futuro.
Muchas gracias. sobre lo que pueden ser los gargalos para el desenvolvimiento de los sistemas alienticos que la gente está criando, porque estamos avanzando bien con diferentes escuadres de AI Factory, otros teams fuera de AI Factory, criando alientes, testando, evoluyendo, mellorando performance, etcétera.
Buena idea de que para final de año o comienzo de año que viene esos sistemas van a comenzar a formar parte de la operación, no simplemente nuevos sistemas que estamos desenvolviendo, más realmente operando acompañía en diferentes frentes, en diferentes ámbitos. Estaba pensando los posibles cargados que alguien te va a encontrar para que eso pueda acontecer. Tenemos tres temas que son críticos. Uno primero era memoria, que ya comentamos, la capacidad de crear esa memoria transversal, para que todos los sistemas científicos.
Cualquier peso va a crear allentes, evoluir, etcétera. Más entre unos meses queremos comenzar a tener una plataforma robusta, sólida, para poder trabajar de forma créditas en acriachado de allentes. Tanto internamente como inclusive de sistemas de agentes externos, como pueda ser Concierra, Vitrix, etcétera. Y tercero, tener esa plataforma de monitoreamiento o alertamiento supervisado de las plataformas de agentes que están operadas.
Un solape con el tema del portal de Operazoes, que también estamos comenzando ahora ya, solo para remarcar para todos vosotros, esas tres cosas que está en la cabeza, que va a ser importante trabajar juntos en la definición, diseño y comenzar a ejecutar esos proyectos.
tres frentes. Memoria para los agentes, plataforma única para crías de agentes, en todas las vírus, productos, funciones, etcétera, y plataforma para operación, supervisión, monitoreamiento, al tratamiento de agentes.
Muy bien, vamos allá, ahora en la secuencia del BPM mandamos por aquí el documento que vamos a estar hablando ahora. Durante las últimas semanas empezamos a profundizar en un concepto que estamos queriendo lanzar internamente que está aquí me ajustando aquí a mi vida en un concepto que queremos lanzar internamente y que la gente acha que tiene bastante potencial está súper alineado
con la estrategia que teníamos como empresa desde hace mucho tiempo y con algunas de las frases que siempre hablábamos que era que el contexto realmente cambia el juego de las personas. La capacidad de tener performance de las personas está directamente relacionada con la cantidad de contexto que las tienen. El problema es que cuando el bicho va virando grande.
cada vez es más difícil tener contexto y eso nos traba, ¿no? Y tengo un concepto que el mercado llama bold model, que estamos implementando o que estamos queriendo implementar. y que no es más que una memoria colectiva de nuestra operación, de lo que sucede en Acreditas. Y obviamente, empresas como Perfil de Acreditas, de Autocrecimiento,
de mucha innovación aconteciendo. Ese objetivo de crear una memoria operacional viva de la compañía cobra especial relevancia. Evita tener dependencias. Y esto en un lado defensivo, pero también en un lado proactivo, en un lado de ataque. Es un pensamiento de que la información fragmentada que tenemos
puede ser unificada con el objetivo de mejorar nuestro entendimiento en general de lo que es acreditar, de cómo funciona, de cuáles son las alabancas, de lo que está sucediendo, etc. Entonces aquí vamos a dedicar estos 20 minutos para revisar los conceptos y el direccionamiento que estamos haciendo de lanzar un piloto.
Hay más de 50 personas que están aquí dentro del equipo de liderazgo y el resultado de este piloto queremos que sea la base para escalar esto para el resto de la empresa. Mi objetivo de piloto es probar que la gente consiga crear ese tipo de repositorio conjunto de sabiduría.
porque es un objetivo muy legal, muy bueno. Estoy muy emocionado con lo que los equipos están empezando a hacer aquí dentro del modelo de gol. En la primera parte vamos a hablar sobre el porqué. ¿Por qué esto es relevante? Y al final está mucho relacionado con democratizar el acceso al contexto.
Muchas veces me encuentro sentado en reuniones donde yo soy la persona con más contexto de la sala. con mucha diferencia, muchas veces, ¿no? Y ahí lo que estamos intentando buscar es que ese contexto se traslade para la organización como un todo, ¿está bien? Entonces, que todos consigamos saber lo máximo posible.
Lo que sucede es increíble, es como tener 1.700 CIOs en todo el mundo. Ese es nuestro objetivo, eso es lo que estamos intentando buscar. Una visión compartida del mundo. El problema que tenemos hoy es que estamos ciegos en el modo en que tomamos decisiones, en el modo en que pilotamos la organización.
¿Dónde hoy está la información? Está dispersa en un montón de lugares diferentes. Tenemos conversas y decisiones siendo tomadas en Slack. reuniones, dashboards, documentos que son compartidos, e-mails que fican en nuestras casas postales. Y después también un lado un poco más cualitativo, más conceptual, que es una memoria un poco tribal que existe en cada área. Esos usos normales, esas costumbres normales.
Cómo se hace algo, que es un conocimiento que no está ni escrito, es conocimiento no escrito que tenemos y que está latente ahí dentro. Sólo que cuando las personas fueron mudando, ese conocimiento en muchos casos se fue perdiendo. Estamos queriendo consolidar todo esto en un solo lugar para conseguir operar mejor la compañía. El resultado de esto es que cada líder tiene una versión diferente de lo que está sucediendo.
Las decisiones son tomadas, en algunos casos, con contextos parciales o elevando la decisión para encima. ¿Por qué? Porque el cara de encima tiene un poco más de contexto. Si yo estoy en mi área y tengo un jefe, y ese jefe tiene otras áreas lideradas por ese jefe, es mejor elevar para encima porque el cara de encima siempre tiene mejor contexto. Estamos intentando matar eso.
Cuando las personas salen, ese conocimiento va con ellas, se pierde. Y por último, que ahí engancha muy bien con esta parte que estábamos hablando del contexto de los agentes, No podemos tener agentes buenos si no tenemos un contexto bueno. Nosotros funcionamos con contexto, sin contexto no tenemos agente o no tenemos buena performancia. Claro, por el momento, si alguien quiere pararme.
pues me paren, si no, me voy tocando por aquí y solo sobran cinco minutos para papo. A consecuencia de esto, una llívida de contexto. con mucho desalineamiento, no sé por qué estamos haciendo algo, se pierde. A veces un boarding de una nueva persona toma muchos meses, demora tiempo.
Y no solo es un onboarding de una persona nueva, sino que a veces es un onboarding de una persona que troca de posición. Tercero, muchos diagnósticos son hechos en áreas diferentes y de forma repetitiva. Y por último, muchas de las decisiones que tomamos no están hechas con todo el contexto organizacional que tenemos y tampoco acabamos sabiendo por qué tomamos esa decisión, que queda ahí.
en un mito de una decisión que fue tomada porque nos perdimos cuál fue el contexto de esa decisión. ¿Qué es el modelo del mundo? Él viene de una teoría de ya, que fue inicialmente creada por Yann LeCun, que es un tipo que quedó 15 años en Facebook, científico de...
D.A. es súper renomado y dice que el modelo mundial no es más que una representación. y dar realidad de cómo la realidad que tenemos funciona, cómo opera, es un sistema interno y que está continuamente siendo actualizado.
En base a ese sistema, podemos entender la realidad, hacer una mejor predicción de las consecuencias de esa realidad o de nuestras acciones y tomar ahí un plan. una serie de acciones. Entonces, el framework que acabo haciendo, yo observo la realidad, yo represento esa realidad, hago una predicción y actúo, planeo.
y tomó decisiones. ¿Cómo llevamos esto a la teoría? Para la práctica. ¿Y cómo mudo al mundo? antes de tener ese World Model y cuál es nuestro objetivo después de tener ese World Model. O que la gente oye, herramientas dispersas en silos. La gente quiere tener una capa continua, homogénea y actualizada de inteligencia, de dados.
la realidad. Segundo, hoy buscamos las informaciones de forma manual y parcial. porque no conseguimos atacar a todo, todo está en diferentes lugares, tenemos que ir pediendo una área para otra, ese conocimiento para encontrar él, objetivo como world model.
es que esto sea buscado de una forma conversacional y que no se necesite tener interacciones entre personas para encontrar información. que estemos atacando directamente a fontes. Tercero, cada vez que a gente hace un análisis hoy en día, muchas veces a gente tiene que comenzar desde cero. Montamos un documento comenzando desde cero, y por ahí que va, ¿no?
Ahí, nuestro objetivo es que el contexto esté predefinido y esté siempre disponible y update, esté ya esté actualizado. Cuarto, las decisiones son hechas en muchos casos de una forma, con un contexto individual, lo que yo conozco, porque si no, nos quedamos con aquel tema de...
análisis parálisis o a gente demora mucho tiempo a tomar las decisiones. Precisamos de mucho consenso entre muchas áreas. Nuestro objetivo es que Las decisiones forman parte de un contexto organizacional. Están atacando ese contexto organizacional común. De forma que si una persona tiene un contexto organizacional común, ella misma puede tomar las decisiones. Estamos queriendo democratizar ese acceso.
Y por último, la memoria organizacional se va con las personas. Hoy en día, nuestro objetivo es que la memoria persista, que creemos una mejor creencia, una creencia que sea independiente de cada uno de nosotros. que si a Sergio alguna cosa acontece con él mañana, que la gente no perca todo ese contexto de Sergio, que Sergio tenía volcado al máximo, el máximo de ese contexto, que tenía volcado para todo el mundo.
y a ver el disponible.
Tengo una cosa que estoy súper empolgado y que estoy hablando con algunos de vosotros, que es tener una narrativa real-time, que básicamente sería el equivalente a un... las noticias 24x7, en cada momento, quién me habla o qué está aconteciendo en la empresa, total por área. Entonces, el World Model viabiliza...
este tipo de situación, donde tenemos una serie de inputs, datos estructurados, transcriptos de reuniones, conversas de Slack. documentos que están siendo compartidos, estatus de operación, etcétera, que son volcados en una camada. que sintetiza la información. Entonces, escoge las cosas que son relevantes, porque si no, el exceso de datos, el exceso de información no sirve para nada. Necesitas la información justa.
Tienes que tirar el ruido y estar únicamente con lo que realmente es relevante. Hay muchas de nuestras conversaciones, muchos de nuestros datos que... que son irrelevantes, no dicen nada. Tenemos que conseguir que esa capa de sintetización, esa cámara de sintetización, que nos permita ir para el tercer punto que es un apuche.
Es una narrativa preparada para la gestión, que no sea una narrativa que solo explique el filme. sino que además de eso esté consiguiendo hacer la trazabilidad para la fuente. ¿Por qué estoy diciendo esto? ¿Por qué estoy diciendo que el consignado privado está yendo bien ahora porque aumentó la originación?
y los herramientas que hemos usado para ello. Habrá datos estructurados aptos para la originación, pero habrá transcriptos de reuniones, Júlia aquí hablando sobre algún impacto que sucedió, conversaciones entre Júlia y el equipo de Júlia. que ya sucedieron, documentos que están rodando y que están siendo hechos, etcétera. Entonces, lo importante es la trazabilidad. Siempre que creo una narrativa es muy poderosa, siempre que pueda ir para atrás para tener confianza.
que la gente está viendo. Entonces, la narrativa real-time. Es popular esta, que no gusta, y hay un negocio de jerarquía, que creo que Te estoy dedicando bastante tiempo para explicar por qué estamos haciendo esto, por qué este movimiento. Porque si la gente no entiende, después la gente se confunde en la execución.
Y hay este concepto que estamos hablando últimamente, que la jerarquía organizacional tiene un motivo de existencia, que no hay ninguna persona que individualmente consiga tener todo el contexto. Por tanto, lo que se hace es crear hilos de contexto. Cada hilo con un contexto limitado, ahí la persona sí que puede conseguir operar.
Entonces este concepto viene del imperio romano, donde la legión estaba estructurada simplemente en capas, en camadas de gobernanza, en camadas de... de jerarquía, ¿no? ¿Acredita si cualquier empresa moderna hace exactamente lo mismo? A gente tiene un CEO, tiene un C-Level, tiene un grupo de ejércitos, directores, team leaders, hasta llegar a un individual contribuyente. ¿Por qué? Porque el cariño que está ahí abajo...
como individual contributor, y no consigue enxergarlo todo. Entonces, simplemente vamos puxando contextos individuales y llevando para cima. Esa jerarquía existe, por tanto, por un problema informacional. Si Uds. fuese omnisciente, si fuese un dios, no necesitaría de esa jerarquía. Podría ser mucho más caótico, mucho más fletch.
Cuanto mayor es el problema informacional, mayor es la necesidad de jerarquía. Entonces, ¿qué estamos haciendo? Cuando nosotros... resolve el problema informacional, de repente podemos pensar en la jerarquía de una forma diferente. Entonces, la ambición que siempre tenemos de hacer un fláter en la estructura organizacional...
va a ser más posible, va a ser más viable, ¿sí? Entonces, esto no es sólo relevante para mejorar nuestra performance, sino también para cambiar el modo en que se estructura. el modo en que operamos como empresa. Queremos democratizar el acceso al contexto y, de esa forma, viabilizar que las personas puedan trabajar sin necesitar una camada.
de report que consolida la información paso a paso, ¿está bien? Ese work model se integra dentro de toda una serie de herramientas que ya operan acritas, herramientas conceptuales, ¿no? A gente tiene un brain, una AI factory, a gente tiene una serie de cadencias y rituales.
de gestión, tenemos un proceso de onboarding, tenemos una serie de decisiones. El modelo mundial viabiliza performar mejor en cada una de estas dimensiones. No es que todo esto deje de existir. Continuamos teniendo un sistema operacional de créditos que está basado en una serie de rituales.
transmitir información. Si somos mejores en el modo de transmitir la información, podemos reducir algún tipo de rituales y sustituirlos por otros, que nos va a permitir ganar en densidad. de energía cognitiva en estos rituales. Entonces, ¿qué queremos hacer? ¿Cómo construimos?
ese World Model, ¿está bien? Obvio, aquí es lo más complejo de todo, y por eso la gente va a tener que ir paso a paso. Pero hay cosas que ya están siendo construidas dentro de ese World Model, inclusive sin la gente saber, o sin necesariamente estar haciendo referencia al World Model, cuando pensamos...
En datos estructurados, el proyecto de Loan Account busca la creación de un World Model asociado a datos estructurados para temas bien cuantitativos y bien que están dentro de nuestro corpo. Entonces, obviamente, lo que acabamos de hacer es formar una parte estructural dentro de este nuevo modelo de crédito. ¿Por qué? Porque tiene acceso al dato puro real, lo que está sucediendo.
con aquel crédito en cada momento. La creación de ese board model, la gente está pensando en cuatro capas. Tiene una primera capa que es una fundación de dados. Esto no estamos hablando de nada nuevo. Probablemente es una de las cosas que más avanzamos estéticamente.
pero que nosotros sufrimos más. Entonces, durante el 2026, yo creo que estamos haciendo un movimiento muy fuerte en la fundación de datos, donde estamos unificando equipos que tienen acceso a datos brutos para que de esos chimes se emane ya un dado pronto para consumo. Este tipo de cosas que la gente está intentando crear en esa primera capa de fundación. Dados prontos para ser analizados en un solo lugar, una single source of truth.
Una segunda capa, que está asociada a documentos y conocimiento, es a cómo funciona Creditas, cuál es nuestra estrategia, cuáles son los análisis sobre aquellos dados que yo tenía colocados ahí abajo. Esas informaciones muchas veces están en documentos de Google Drive, están en documentos de Dropbox, están en Confluence, están en Notion, en diferentes artefactos que la gente usa.
para destilar esa fundación de datos. Muchas veces son los monthly reports que tenemos y que consolidan y dan coherencia. Hay una tercera capa que son las cosas que acontecen en nuestro día a día, esta conversa que está aconteciendo ahora mismo. Y esta conversa, muchas veces, no es ni documentada. Hace algún tiempo que ya estábamos siendo un poquito más serios sobre esto.
¿Por qué? Porque la relevancia de esta conversa, de conversas como esta, es muy alta y realmente pasa conocimiento, pasa conocimiento de una persona para 60 que estamos aquí sentados en esta reunión. Algunas de estas cosas que estamos hablando son relevantes para empresas enteras. Esto sucede en reuniones síncronas.
Acontece en conversas de Slack, en procesos de toma de decisión, en e-mails que la gente tiene, etcétera. Entonces, es una tercera capa de conocimiento que está dentro de esa arquitectura de World Model. Y finalmente, la última capa es una capa de Reasoning, una capa de narrativa, donde juntamos todos esos diferentes componentes y ahí ya sí, con datos, documentos.
y conversas, creamos una narrativa centralizada, pronta para consumo, que ya ahí puede en cada momento estar traspasando la idea de lo que está aconteciendo. dentro de acreditarse. Con eso la gente está lanzando ahora un piloto. La gente tiene como objetivo hacer este piloto entre in-person, entre in-person de ahora de junio e in-person de septiembre. Ahí tienen prácticamente 90 días.
donde la gente pegó 50 lideranzas, ya todos vosotros sabéis quiénes son, y nuestro objetivo es que aquí estamos tocando tanto funcionales, como B.U.s, productos, programas, todo está adentro. tenemos que, durante 90 días, enfocar en esas 50 lideranzas y que esas 50 lideranzas apliquen un manual, un manual desde el punto de vista de...
es hacer la transcripción de reuniones, juntar los documentos y colocar un repositorio único, identificar cuáles son los datos que son relevantes para la agencia, etc. Con eso, vamos a hacer un asesoramiento. en base a tres criterios. Primero, que Oval Model nos permita entender a realidad lo que está aconteciendo.
con las fuentes ciertas de dónde proviene aquella información. Segundo, que nos permita crear una narrativa en real-time de lo que está sucediendo en la empresa. Tercero, que las lideranzas estén curchindo o uso de esa, que casi que no hay ni ferramenta en esos 90 días, más de ese formato de trabajo, que comencemos a experimentar.
en cómo lidar con ese world model. Dos o tres pilares de estas cosas y ya acabamos ahí. Y dejamos cinco minutillos para una o dos preguntas. El primer pilar es Meeting Transcriptions, entonces todas las conversaciones de esas 50 personas con cualquier persona de Acreditas, vamos a hacer transcripciones, no grabaciones sino transcripciones para poder documentar y juntar.
en lugares únicos. Obviamente aquí hay siempre los clásicos desafíos intelectuales de privacidad y confidencialidad, etcétera. La gente va a tener que acostumbrarse. a tener ese tipo de cosas. Del mismo modo que en un documento no coloco cosas que sean extremadamente privadas o parecidas, en las conversaciones tenemos que ir también con cuidado, si son temas muy personales o lo que sea, ir con cuidado en qué foro hablamos sobre esos tópicos.
El segundo pilar es la consolidación de los documentos. Vamos a pedir a todas las liderazas que identifiquen los documentos que son relevantes para la actuación de aquella área. Juntaremos todo eso en un repositorio único e intentaremos buscar indexación, tirar duplicidades entre los documentos, etc.
Tercero, intentar crear una conexión con los datos donde las personas tienen... conexión con donde las personas tienen sus dados. ¿Eso qué quiere decir? El modelo finalista es un modelo donde la gente se integra con nuestros propios bancos de dados. la gente no va a conseguir entregar integraciones con APIs, con MSPs, con nuestros bancos de dados. Pero sí que vamos a poder identificar una serie de repositorios de información.
a veces son Excel, a veces son files CCB, que tienen gran parte de estas informaciones, no con el máximo grado. de detalle, pero sí con una capa que ya nos permite interagir al mismo tiempo con conversas, con documentos y con datos. Y con eso, yo ya paro ahí.
La visión que tenemos es que una empresa AI First no puede existir sin tener toda esa unificación del conocimiento. Por eso, para nosotros es súper relevante. Nos va a permitir tener mayor velocidad, mejorar la calidad de nuestro trabajo. y garantir que tenemos continuidad de negocio, inclusive cuando más personas se te acompañen. Paro ahí y a una o dos preguntas sería bacán.
Ricardo, Marcos y Jan, que vosotros colaboraron ahí también en los documentos. Si tenéis algún comentario o alguna cosa que me dejéis, pueden saltar ahí.
Yo iba a dar espacio para hacer la pregunta, Sergio, pero si nadie tiene más preguntas, solo un comentario muy rápido en términos prácticos, nos vamos hoy. divulgar para las adherencias que están en el piloto la forma en que van a interagir en términos concretos con esta base de datos, que va a ser vía Cloud, con una skill que fue creada por el equipo de Fabricio y otras personas también.
Pero yo creo que eso es todo, nada complementario, dejar espacio para las interacciones. crea una bagunza y nadie consigue tener ese conocimiento de la empresa. Pero una duda que yo tenía aquí, Sergio, en la parte de la decisión. Tenemos un pedazo regulatorio aquí, tenemos una empresa que es regulada.
¿Cómo ves dentro de este proyecto las decisiones de una empresa regulada? en un piloto, inclusive en la evolución de un piloto de World Model, yo no veo aquí entrar en toma de decisión. Estoy mucho más en la estructuración de información, mucho más que en toma de decisión.
Por otro lado, operating system de créditas ya tiene un moncho de decisiones siendo tomadas de forma automática, aprobación de crédito, pricing. Todo eso son decisiones que están siendo feitas en nuestro negocio en cada empréstimo. Esto no tiene nada que ver con IA, esto tiene que ver con una empresa moderna, toma decisiones de forma automática. Eventualmente, algunas de las decisiones que la gente toma
serán tomadas de forma automática. Pero probablemente estemos muy lejos de eso. En una decisión de pricing o de aprobación de crédito, que toca mucho la área de OCE, Rómulo. Los datos de entrada, conseguimos tenerlos muy estructurados. Entonces el put es si no y cuál es el precio. Entonces es como muy corto. Cuando entras en una decisión, por ejemplo, de cuánto crezco en el próximo año o cuánto invisto en marketing en el próximo año.
La cantidad de variables que se toma y las nubes de la decisión probablemente son mucho más complejas. Entonces, no estoy en el mundo de la decisión, estoy en el mundo de la consolidación de la información. Eso es un apunte sobre eso que probablemente cuando alguien te comence a escalar eso y no solo a gente también otras compañías o reguladores supervisores van a querer entender y va a tomar un tiempo para ellos.
también a su propia mudanza cultural, ¿no? Pero la verdad es que este sistema va a permitir tener mucha más trazabilidad de las decisiones, ¿no? Ahora mismo, si tenemos preguntas o ACN, etc., en algunos casos, poder responder con trazabilidad real los sistemas, etc.,
puede tornar un poco complejo, con esto va a tornar mucho más fácil, de alguna forma, o ambiente de control, la compañía desde el punto de vista de regulación, vamos a poder mejorar en dar respuestas sólidas. A ver, un ladón, ¿no? Obrigado, Ricardo. Cayo, vos se último, un minuto. Bueno, cuando hablamos de machine learning tradicional, hablamos mucho de gobernanza de datos, de encontrar la fuente real, universal de aquel dato.
En este escenario de IA, hablando de información, ¿estamos discutiendo de alguna manera cómo hacer la gobernanza de esta información, de saber dónde está la fuente de la información? Porque imagino que esto va a comenzar a venir de muchos lugares conforme vamos abriendo esto, ¿no?
La buena parte es que este tipo de información ya nace con una fuente muy clara y ahí lo importante es la trazabilidad, que es lo que estábamos hablando antes. Si yo creo una narrativa, lo importante como lengua es la narrativa con los datos fontes. Dados fontes que pueden tener, como estábamos hablando, un dado numérico, un KPI, tiene una presentación, tiene una narrativa.
¿Qué pesa más? ¿Un dado? ¿Una presentación? ¿O una transcripción? Entonces, tendremos que crear los pesos y las ponderaciones, efectivamente, y mapear claramente las fuentes. Esto definitivamente es parte del trabajo do piloto, identificar cómo funciona ISO y definitivamente va a tener que entrar ahí dentro. Turma, tenemos aquí un hard stop. Superobrigado. Chao, chao.
Gracias.

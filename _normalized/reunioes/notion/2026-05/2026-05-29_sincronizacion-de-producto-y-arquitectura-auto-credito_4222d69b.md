---
title: Sincronización de Producto y Arquitectura - Auto Crédito ‣
date: 2026-05-29
datetime_madrid: "2026-05-29 15:07"
datetime_brt: "2026-05-29 10:07"
source: notion-meeting-notes
notion_page_id: 36fed3be185b8039a2adc27e4222d69b
notion_url: "https://app.notion.com/p/36fed3be185b8039a2adc27e4222d69b"
series: Alinhamento Semanal
type: Weekly
language: ES
topics: [AutoEquity, Nova esteira, Top-up & CCB-Mãe, Data & CRM]
people: []
has_summary: true
has_transcript: true
transcript_words: 7712
raw: _raw/reunioes/2026-05-29_sincronizacion-de-producto-y-arquitectura-auto-credito/notion-4222d69b.md
raw_id: reu-2026-05-29-sincronizacion-de-producto-y-arquitectur-2
---

# Sincronización de Producto y Arquitectura - Auto Crédito ‣

## Resumo

### Análisis de Conversión y Desempeño
- La conversión de la pantalla de propuesta en la arquitectura nueva es del 11%, significativamente menor que el 32% del autoservicio para el mismo público
- La hipótesis principal es que los clientes no reciben el mensaje de aviso cuando la propuesta está lista, ya que algunos procesos del motor de crédito toman tiempo y los clientes no ven indicación de cuándo actualizar
- El flujo de fallback mostró mejora, pero la rendición de crédito subió solo a 2.3% (desde \~1.9% la semana pasada) debido a cuestiones de stock
- Hay una diferencia significativa en aprobaciones: 575 aprobados en cadena antigua vs. 716 esperados (quienes fueron aprobados en la nueva cadena)
### Problema de IK (Alienación Fiduciaria) y Ajustes Realizados
- El principal cuello de botella es que clientes con IK son aprobados en la nueva esfera pero negados en la antigua
- **Ajuste implementado:** Filtro en APQ para que clientes que declaren IK vayan directamente a la esfera antigua
- Aún existe divergencia porque el proxy de deuda del bacén solo existe en la esfera antigua
- Clientes que omiten información de IK seguirán siendo aprobados inicialmente en AC pero negados en Rezone/contrato
### Ítems de Acción - IK y Conversión
- [ ] Tati y Ro reunirse esta tarde con equipo de motores para validar políticas aplicadas en esfera antigua
- [ ] Llamar a Nolasco para discusión (aunque puede estar fuera por cirugía de hijo)
- [ ] Alinear con Lucas y Chris Weber sobre el impacto en originación de la performance actual
- [ ] Esperar maduración de leads en nuevo flujo de 7 días de descarte para entender conversión en fallback
- [ ] Mirar datos en visión de safra (no solo producción) para comparar correctamente
### Problemas de Calidad de Datos en Mixpanel
- El equipo de Design está encontrando múltiples problemas con datos de Mixpanel: eventos duplicados, eventos que no funcionan correctamente, y latencia en el disparo de eventos
- Los problemas afectan a múltiples productos: Auto, Home Equity, Beneficios y Seguros
- El equipo de datos está apoyando en el diagnóstico y creando una planilla con inconsistencias
### Ítems de Acción - Datos y Analytics
- [ ] Equipo ser criterioso en implementación de eventos de Frontend en Mixpanel, con acompañamiento del equipo de datos
- [ ] Rafa compartir diagnóstico completo de inconsistencias de Mixpanel cuando esté listo
- [ ] Tati y equipo IDEA compartir datos de Mixpanel y Purge para definir acciones necesarias
- [ ] Rafa analizar 340 grabaciones de Hotjar disponibles para complementar análisis
- [ ] Equipo reunirse con Data para aprovechar eventos de frontend implementados
### Actualizaciones de Roadmap - Componentes y Features
**Entregas Completadas/En Progreso:**
- Ficha de cartón lista, alineando con Gaby y Nalu para subir la semana que viene
- Eventos de frente implementados ayer
- Portal de operaciones con decisiones asistidas implementado por equipo de CJ Tools
- Hub iniciado: primera fase será estatus de propuesta, segunda fase serán los reflujos
- Nueva experiencia del Hub se hará en nuevo Design System
**Vistoria:**
- Dividido en tres partes: componente, portal de operaciones, y decisiones asistidas
- Componente se finalizará a comienzo de próxima semana
- Portal de operaciones en progreso, decisiones asistidas refinadas para comenzar desarrollo próxima semana
**Otros Componentes:**
- Migración de API de asignatura de contrato (1.9 a 3.0) finalizada, falta solo creación de pantallas
- Biometría y documentoscopia: 12 tasks en code review, no se bloqueará de nuevo
- Componente de residencia: construcción iniciada
- Componente de renda: finalizando diseño de flujo para presentar a equipo de crédito
### Ítems de Acción - Componentes y Portal
- [ ] Lucas finalizar componente de Vistoria a comienzo de próxima semana
- [ ] Gui crear pantallas de asignatura de contrato (migración API ya completa)
- [ ] Raúl volver de vacaciones la semana que viene y pasar por layout limpio para Hub
- [ ] Si necesario, desarrolladores solicitar acceso a DevMod con Carol
- [ ] Crear roadmap automático actualizado basado en PMO/planilla
### Decisiones Asistidas y Portal de Operaciones
- La lógica de decisiones asistidas hace que formalización trabaje por tareas específicas (vistoria, renda, residencia) en lugar de proceso de inicio a fin
- Las tareas pueden ser asignadas a diferentes personas o a agentes de IA
- Después de completar las tareas, debe volver a la política de contrato para tomar decisión final
- El proceso es independiente de si lo ejecuta un humano o un agente de IA
### Ítems de Acción - Portal y Operaciones
- [ ] Lucas hacer doble clic con equipo de fraude para garantizar alineamiento de conceptos sobre políticas de contrato
- [ ] Rafa trabajar con Eri en material de onboarding para entrenar personas que usarán nuevas tareas del portal
- [ ] Carol coordinar con equipo de operaciones el entrenamiento (diseño apoyará con materiales)
- [ ] Crear roadmap quebrado con entregas detalladas para mejor visibilidad
### Integración con Agentes de Back-office y Fábrica
- Agentes de back-office aún están en periodo de prueba, idea es usarlos para final de Q3
- Los agentes entrarían haciendo el papel del equipo de formalización
- Hay preocupación sobre duplicación de trabajo y gobernanza - agentes deben usar exactamente mismo proceso que humanos
- No será plug and play, requiere desarrollo y trabajo de gobernanza
### Ítems de Acción - Back-office y Agentes
- [ ] Aurelio tener conversación técnica el martes para entender flujo completo de solución de back-office con equipo de Affective
- [ ] Organizar mejores EIAs, llamar a Deca y María para alinear planes
- [ ] Tener conversaciones recurrentes con equipo de back-office para acompañar y trazar necesidades
### Discusión sobre Simulador/Calculadora en Oferta
- Sergio planteó mejorar experiencia de oferta con simulador más flexible para que cliente pueda simular diferentes escenarios
- Equipo de Pricing no está 100% listo para esto aún
- **Decisión:** Separar discusiones de pre-oferta y pos-oferta; equipo actual se enfoca en pos-oferta (después de que cliente recibe propuesta)
- Tema de simulador pre-oferta se discutiría en otro capítulo, posiblemente con lógica conversacional
- Tests similares ya se hicieron en el pasado en ROME con resultados no óptimos
### Top-up: Priorización y Entregas
**Foco de Junio/Q2:**
- Reestructuración y refinanciamiento de CCB Filhote
- Débitos vehiculares (aproximadamente 15% de los startups) a partir de próxima semana
- Migración de top-up en versión CCB-MAY
- Garantizador, cambio de fecha de vencimiento, y corner cases (Renda, Residencia, Vistoria)
**Decisiones de Priorización:**
- Se priorizó débitos vehiculares sobre garantizador para Q2
- Perfiles menores de top-up entrarán en Q3
- Solución simplificada para débitos en Q2, evolución más robusta con team de User Assets en Q3
**Casos de Uso y Reaprovechamiento:**
- Falta profundizar en corner cases y entender qué documentos/información pedir
- Necesidad de políticas claras sobre reaprovechamiento de documentos antiguos
- Por defecto, no pedir nada a clientes internos actuales, tratar excepciones como corners
### Ítems de Acción - Top-up
- [ ] Amanda presentar experiencia la próxima semana
- [ ] Equipo traer volumetrías y use cases próxima semana para definir si necesitan fallback o pueden descartar
- [ ] Zé sumar tema general de fallback que ya impacta originación
- [ ] Equipo de André definir políticas sobre reaprovechamiento de documentos
- [ ] Alinear con Gabriela sobre perfiles de top-up que entran en Q3
### Próximos Pasos Generales
- [ ] Leo alinearse con Tati hoy para traer datos de Acquisition
- [ ] Leo traer progreso de Acquisition al menos cada 15 días en esta reunión
- [ ] Traer roadmap más genérico de todos los equipos

## Transcrição

Y el comparativo del baseline de la conversión de la tela de propuesta, que es el Gargalo, sería... la conversión del servicio autónomo en la arquitectura antigua. El servicio autónomo para ese mismo público. Entonces, si aquí está el 11%, ve la oferta y haga clic en continuar en la pantalla de oferta.
Es eso, ¿no? Es lo que dice este número. El 11% tiene disponible la tela de oferta y escogió la propuesta. Él llegó hasta la pantalla de propósito, él vio esta pantalla, está en los 215 allí, y 11% escogió. ¿Cuánto es este número en el autoservicio para este público?
Aquí sería el 32%. El 32%.
¿Y nuestra hipótesis es que él no recibe una mensaje? ¿No parece frágil esta hipótesis?
Creo que Paulina puede complementar un poco con la cuestión del autoservicio, pero una de las cuestiones que teníamos es que entre el periodo en el que estamos haciendo las propuestas, en el que está rodando la tela de propuestas en sí, Algunos clientes acaban abandonando. Uno de los puntos que hacen es volver a la experiencia, el aviso, el llamado en sí de que él tiene la propuesta de crédito.
Así es como funciona hoy en día, y la mayoría de los clientes vuelven a la pantalla de propuestas exactamente por ese aviso. Una vez que sacamos ese aviso, acaba generando ese tipo de... ¿Sabemos cuánto tiempo demora para rodar este motor? Aquí ya ha rodado, por eso pregunté si él vio la tela de oferta, porque si ya vio la tela de oferta ya superó.
Esa sería una buena hipótesis, yo también lo pensaría, está cayendo en el motor. ¿Por el equipo de motores? No tenemos total control del tiempo, incluso porque algunas exenciones demoran. Cuando estamos rodando un motor de crédito, está rodando un motor.
y las instrucciones. Esto tiene un tiempo máximo que colocamos de espera en la pantalla y muestra una pantalla de... vamos a necesitar analizar más profundamente y el cliente debería ser reengañado. a través de la comunicación. Aquí estás pensando en los pasos, ¿verdad, Zé? Entonces, el paso significa que avanzó en el final, no necesariamente porque vio la tela. Exactamente.
Así que la hipótesis permanece en marcha porque el estar elegible, apto a ver aquella tela, no significa que necesariamente lo vio. Porque probablemente en la jornada ha visto una mensaje diciendo que vamos a profundizar un poco más en esta análisis. Si actualiza la pantalla, probablemente vea el load de nuevo.
Y avanza, hemos visto a algunos usuarios haciendo esto, pero no damos ningún indicativo para que el siga haciendo este comportamiento. La jornada con un sería recibir el whatsapp y dar la secuencia por la mensaje. Todavía estamos sufriendo con los datos, ¿no? Necesitamos esos datos de frente, ya lo dijimos. Eso es lo que yo iba a decir.
En la parte de analítica estamos construyendo con la gente de IDEA, estamos solo pegando los datos de Mixpanel y de Purge para ver cuáles serían las acciones. necesarias para que pasen a una tabla. Creo que este es el punto principal que está atrapando, al menos en el punto analítico. Pero a Tati, si no me equivoco, si dice algo, acabo cortándolo, disculpe. No, solo comenté que los datos de pronto terminamos hoy o ayer, y luego compartiremos con el equipo de datos.
comenzar a tener visibilidad.
Sólo para confirmar, estamos comparando aquí al mismo público. Son personas que vienen al alto servicio en la cadena actual, que también son personas que vienen al alto servicio en la cadena nueva. Eso es, lo que hice fue hacer un corte de público, intenté hacer nuestro servicio, que sería lo mismo que hacemos aquí.
el camino de la elegibilidad, luego ver quién tiene tres licencias, y luego observar su conversación a lo largo del funil de autoservicio.
Aquí yo quería pedir que a gente fuese bien criteriosa en la implementación de estos datos del Frontend Mixpanel, porque aquí en TeamDesign estamos encontrando muchos problemas. con estos datos de Mixpanel. Y el problema no necesariamente está en Mixpanel, estamos entendiendo que tal vez los problemas que ya tenemos hoy estén de nuestro lado en la forma como el evento fue implementado.
Así que el equipo de datos nos está apoyando. Quiero pedirles que tengamos cuidado en la implementación y que estemos con el acompañamiento de datos para que no tengamos que volver a eso después y resolver un problema. Hay una cuestión en la plataforma de Mixpanel que estamos entendiendo, pero también hay una cuestión en la forma como el dato fue implementado aquí, que estamos descubriendo que en algunos casos está duplicado, no está siendo enviado de la manera correcta, en fin.
Entonces, creo que vamos a tener un poco más de gobernanza en ese sentido. Vale, vamos a tratar con usted entonces, Carol.
¿Qué significa esta forma de implementar un evento, para mi aprendizaje? Hicimos un primer conversación con el equipo de datos esta semana, y parece que ya es un problema conocido de ellos, pero les dieron un ejemplo de que a veces hay dos eventos de frente,
que en práctica significan la misma cosa, solo que uno está funcionando y el otro no, y entonces lo que vemos en el Mixpanel es lo que no está funcionando. Entonces hay estos casos de duplicación de eventos, hay casos de eventos que se disparan mucho después
de lo que sucedió, y hay una latencia, y acabamos viendo datos errados allí. Yo puedo compartir contigo, cuando tenga un diagnóstico más completo, yo puedo compartir contigo. Rafa está liderando esta frente aquí en el equipo de diseño, y estamos construyendo una planilla con todas las inconsistencias que hemos encontrado en todos los productos.
Y el equipo de datos va a ir a mergullar en esta planilla. Y lo que ellos van a hacer es decirnos dónde está el problema y cuál es el equipo que debería trabajar en ese problema, desde el punto de vista técnico. Entonces, cuando yo tenga este diagnóstico, puedo compartirlo contigo y así discutiremos juntos.
No es sólo aquí en Alto, estamos viendo este problema en Home Equity, es un problema muy grande, inclusive es donde tenemos el mayor problema, y también hay beneficios, también hay seguros, así que vamos a profundizar en eso en los próximos días. Un saludo.
Zep, ¿hay más cosas aquí o pasamos a la próxima? Aquí puedes pasar a la próxima. Aquí es la cuestión del flujo de fallback. Entonces, como pueden ver, no tenemos una conversación tan buena, estamos batiendo las dos cosas. Pero mejoró, ¿eh? Mejoró un poco. Pero creo que el punto es... Y entonces, si quieres explicarle a la gente cómo quedó el punto de la cuestión de la diferencia de aprobación de crédito entre la historia antigua y la historia nueva.
Creo que vale la pena. Espera, Zé, ayuda, ayuda. Necesito ayuda, gente. Como pueden ver, ¿qué mejoramos? ¿Cuál es el número que estás hablando? Hay varios números en la pantalla. ¿Versus cuál es la base? Bueno, vamos allá. Este es el punto principal. En cuanto a la origen, como pueden ver allí, son las etapas en las que vienen los vídeos.
La mayoría viene de aprobado en isención. Aún no veremos en la tela de la propuesta, la elección de propuesta, por un punto de días, hasta que empiecen a caer estos líderes. Entonces, tenemos 7 días hasta que el líder esté parado y caiga para el fallback.
Fue esa la regla que ajustamos de descarte. Exactamente. Estaban 30 días y ajustamos para 7. Exactamente. Ese fue un punto que trajiste la semana pasada, ajustaste esta semana, así que todavía tienes un periodo. ¿De qué estamos hablando aquí? La semana pasada, la rendición de crédito estaba bajo los 2%. Estaba bajando, si no me equivoco, 1,9%. Algo así.
subió un poco para 2.3 por una cuestión de stock, pero aún así no llega a la arreglación que hicimos en la cuestión de aprobados. Entonces, si ves ahí... La cantidad de aprobados que está en la tarjeta antigua es de 575. En tesis debería estar 716, que es quien cayó en la isención.
que fueron personas que fueron aprobadas en crédito en la nueva cadena. Entonces vemos que en la antigua cadena no están siendo aprobadas. y este es uno de los gárgalos que estábamos teniendo. la actual y la nueva. No, no es eso. Él se declara que tiene IKEA en la nueva esfera, la nueva esfera no soporta a IKEA. Nosotros negamos en el final, en la política de contratos, y el líder cae en fallback si vemos este escenario.
calculamos todo como si no tuvieramos IK, ¿sí? Está bien. El problema es... Pero está teniendo. Sólo que está teniendo. Este filtro no estaba sucediendo en la APQ. Sí. No es perfecto, porque el cliente puede omitir la información, pero mitiga un poco. Al menos la persona que declara que tiene un I.Q. ya no cae para la esfera nueva, ya va a la esfera antigua.
Ese fue el ajuste que ya subimos. Si el cliente dice en el formulario que tiene un IK y declaró que tiene una deuda en el vehículo, ya va a la estera antigua, ya no viene a la estera nueva, y eso ya es una parte del problema. Tenemos una segunda parte que aún no hemos anunciado.
que es el proxy que hacemos en AC, considerando la deuda del bosén. Esto solo existe en la estera... es antigua, no existe en la esfera nueva todavía, ¿ok? Entonces, para estos clientes va a existir un escenario de... no sé si llegará a negar aquí o dar un greyzone cuando encuentre un...
un débito en el bacén, en este PROX, no sé el comportamiento exacto en la estera antigua, pero la estera nueva no tiene ese comportamiento todavía. Entonces vamos a ver una divergencia todavía. Debe disminuir por cuenta de este ajuste que hicimos en la APQ.
Pero como es una información declarada, el cliente que omitió la información de un IK se va a aprobar en la esfera 9 en el primer momento en AC, pero va a ser negado en Rezone, en el contrato. y luego se vuelve prestera antigua, así que todavía vamos a ver una diferencia aquí hasta igualizar este punto del IK en el AC de la prestera nueva.
¿Qué es la causa principal del problema? No deberíamos negar en la antigua hoja por causa de una próxima de qué? Sí, porque aún no tenemos ese componente para atender ese perfil de líder. En la antigua hoja. Ah, en la antigua. O si le da un Greyzone. Es solo un Greyzone para avaliar si hay que o no confirmar. Creo que no hay ningún refugio. Entonces es un buen punto. Puede ser que haya otro punto aquí.
Necesitamos validar eso. Creo que tenemos que reunirnos con el equipo de motores para ver qué está aplicado de hecho. Pero en mi mente aquí, no deberíamos tomar una decisión basada en una próxima de baño. Usamos eso solo para dirigir la esfera en esa época.
Sí, eso es todo. Está bien. Vamos a hablar esta tarde, Ro. Creo que en Alaska costumbramos entrar, pero tenemos que desayunar. ¿Me llamas aquí, Tati, en este discurso también, para tratar de ayudar con Nolasco? Yo no sé si él puede entrar hoy, su hijo iba a hacer una cirugía, así que está bien. Él está fuera ahora de mañana, al menos.
Bueno, creo que la mensaje en general está un poco mejor, pero creo que como Zé lo trajo, todavía está abajo. Vamos a acompañar esto de IKEA, así que también vamos a mergullar, porque tal vez no sea lo que va a resolver el problema. Y creo que lo que es importante que traemos aquí es el impacto en la originación. Porque con esa performance peor…
Probablemente está impactando más la originación y creo que es importante traer cuánto está impactando aquí y ver si está bien seguir de esta forma o no, alinear con Lucas y Chris Weber. Entonces, tenemos tres cosas aquí de próximos pasos, si lo entiendo bien. Lo primero es garantizar que estamos pre-filtrando con base en la próxima que informa al inicio en la esfera nueva.
Entiendo que esto ya se ha hecho, ¿verdad, Ronaldo? Muy bien. La segunda cosa es garantizar que estamos aplicando la política en la historia antigua de la manera correcta para no perder ese... tal vez sea un problema antiguo ya, ¿verdad? Sólo lo descubrimos ahora.
Y la tercera cosa es esperar la maturación de los líderes que ahora están en este nuevo flujo de 7 días de descarte para entender si Líderes que desistieron, no descartados, pero que desistieron o que, en realidad, no es que desistieron, no reaccionaron por 7 días, si están teniendo alguna conversión en la esfera de fallback.
Eso es lo que necesitamos hacer. A Isa creo que solo... Solo una cosa que haría aquí es entender que estos números están en visión producción, no en safra. Creo que tenemos que mirar el sáfrago para comparar banana con banana.
Gracias. Y antes de... Ah, voy a pasar a la mapa de audio rápidamente. ¿Alguien? Ah, habla, Rafa. Estaba viendo aquí, Tati, que tenemos... implementamos el Hotjar, y el Hotjar tiene grabación. Entonces, sobre ese punto de los eventos de la frontera, voy a intentar hacer una análisis de lo que tenemos de grabación. Tenemos 340 grabaciones desde que comenzamos.
Vamos a ver si podemos analizar las grabaciones, pedirle a Claudio para verlas y ver si encontramos algo que nos ayude en esa ultranálisis. Era todo lo que teníamos, pero como el volumen estaba bajo, esperábamos aumentar, pero creo que ya tenemos un volumen considerable para ver la próxima semana.
Bien, haré eso. Gracias. Hablando de Roadmap, hay algunas novedades legales aquí. Creo que ya hemos hablado la semana pasada de que la ficha de cartón está lista. Sólo estamos alineando con Gaby y con Nalu para subir la semana que viene. Los eventos de frente también se hicieron ayer, así que vamos a reunirnos con el equipo de Data para poder disfrutar de ellos.
Gays Out mantiene súper a par aquí también. Y el equipo de CJ Tools también implantó ya aquí la parte del portal de operaciones con las decisiones asistidas, que es aquella visualización de tareas. Esa es una parte de la entrega, porque depende de la entrega de los otros componentes. Los otros equipos están trabajando en los componentes de vistoria, renda y residencia para que ellos aparezcan allí también.
en estas decisiones asistidas, ¿sabe? Entonces, esto continúa. Y también comenzamos a trabajar en la Hub aquí, en nuestra Squad. Entonces, ya tuvimos el refinamiento de negocios, refinamiento técnico. ya está comenzando a pegar algunos puntos. Y en esta entrega estamos rompiendo en algunas fases. La primera fase va a ser el estatus de la propuesta, entonces el cliente va a tener visibilidad de lo que ya hizo y de lo que falta hacer. Y como una segunda entrega, va a ser la parte de los refluxos.
para que el cliente pueda acompañar si tuvo algún refluxo y poder tratar ese refluxo con el autoservicio. Puedes hablar, Carol. Tati, solo quería reforzar que queremos hacer esta experiencia en el nuevo Design System. Raúl ya está con el estudio, Carol está ayudándolo y él vuelve de vacaciones la segunda.
y entonces solo necesita pasar por el layout limpio. Entonces, sé que usted dijo que el equipo ya lo hizo, pero solo quería garantizar que esperamos tener esa pasada de los componentes para hacer. Y entonces también podemos comenzar a testar cómo pegar esos componentes vía MCP, cómo hacemos la integración.
con los protocolos todos para agilizar este proceso de hand-off, ¿sí? Y también quería decir que, si es necesario, en C2C estamos haciendo este teste, con los DEVs llegando directamente por MCP, y ellos necesitaron el acceso a DevMod. Entonces, si necesitan el acceso a DevMod para algún desarrollador aquí, pueden levantar la mano y pedirme, y yo veré cómo conseguirlo.
para medir, porque una tarea que está allí va a pasar de un mes y parece que no da sensación de estar entregando. ¿Qué fue entregue de facto? No sé por qué no fue, parece que hay mucho tiempo allí hablando de la misma cosa, pero a pesar de que tenemos pequeñas entregas.
Estoy creando un mapa único para el club para que pueda actualizarse solo. va a ser con base en un PMO, en una planilla, y va actualizando automáticamente. Y es lo que voy a traer aquí para ustedes. Ahí va a estar bien quebradito. No sé si alguien quiere hablar aquí, Lucas, Gui, si quieren hablar un poquito de su parte, tengan la suerte.
Para dar un poco de vista sobre Vistoria, es una gran entrega, la dividimos en tres partes. Es la visión del componente, el portal de operaciones, la parte de visualización de LAPS, que es la actualización, la visualización de la propuesta y las decisiones asistidas.
El componente, creo que en el comienzo de la semana que viene, lo finalizaremos. El portal de operaciones también está en progreso. Y las decisiones asistidas, las refinamos para comenzar el desarrollo. la semana que viene, para comenzar el desarrollo la semana que viene. Pero como vamos a montar este roadmap quebradito, podemos dar esta visión más directa.
detallada para vosotros, ¿está bien?
Bueno, creo que solo para dar una visión mía, además del componente de asignatura de contrato, más la migración de la API de 1.9 para 3.0, ya finalizamos con el equipo de Amanda para alinear cuál es el indicante que ellos deberían llamar para pasar los contratos por contratos. También tuvimos una buena discusión para ver cómo podemos salvar algunas informaciones en el mapa. En fin, ya terminamos aquí.
Pero, Tati, aún falta el componente de asignatura en tela, por eso hay que dejarlo en amarillo todavía. Pero ya entregamos toda la migración de la API, ahora sólo falta la creación de las telas allí mismo. El ajuste de componentes de biometría y documentoscopia lo teníamos pausado, pero dado que estábamos haciendo el refinamiento del componente de residencia todavía, toda la spike descoberta, pudimos paralelizar.
Como la gente está usando mucho IA en el equipo, esta tarea se está liberando y creo que no va a parar de nuevo. Tenemos 12 tasks en CodeReview de estas tareas de migrar, así que creo que no se va a bloquear de nuevo. y ya comenzamos la construcción en el componente de residencia también. De renda, solo estamos finalizando el diseño del fluxo allí. Vamos a presentarlo al equipo de crédito para poder comenzar a construir también.
Entonces, sin impedimento aquí hasta el fin de Q2 para estos ítems. Lo único que cayó es el portal de operaciones de la asignatura de contrato, pero no tiene impacto, porque una vez que... El analista de formalización sólo tomaría una acción sobre el contrato. Por el input del usuario, quiero cancelar el contrato, quiero cambiar no sé qué, y eso genera un fallback para la historia antigua, no hay mucho que hacer el analista.
Entonces, para esta primera entrega no hay problema, ¿ok? Eso es todo.
Tengo algunos comentarios. Primero, tuve algunos conversaciones con el equipo de fraude, que principalmente está mirando las políticas de contrato. Yo haría un doble clic en esto para garantizar que los conceptos estén alineados y que también andemos en paralelo con el desarrollo de la lógica política.
En mi mente, esta lógica de las decisiones asistidas hace que la actividad de formalización sea más por tareas que por el modo en que trabajan hoy, ¿no? Entonces, no pasó por la... por los criterios de la política automática, entonces va a la mesa de formalización y la mesa va allá y resolve de inicio a fin. Yo entiendo que la lógica cambia un poco, en realidad él sólo tiene que hacer una tarea, él va a hacer esa tarea, va a volver y la política se mueve de nuevo.
Creo que esa es la lógica que estamos pensando. Pero solo asegúrate de que esto está bien alineado con el equipo, tanto de decisión como de fraude, que es quien dirige cómo va a ser la política. Porque tuve unos conversaciones y creo que está... No sentí 100% de alineamiento. Está alineado. Está alineado, Lucas. Ayer Vitinho me trajo esta conversa de vosotros y nos reforzamos. Está súper alineado aquí ahora.
Si había alguna duda antes, porque el proceso era diferente, ahora estamos pensando en el mismo camino.
totalmente, varias personas diferentes, y de vuelta al proceso, pero también es posible, también está contemplado que a gente podría. Si yo tengo tres tareas de formalización, vistoría, renda y residencia. Podemos delegar a una sola persona resolver este punto también. Así es. Así le da para resolver de punto a punto si necesita. Total. Mi único punto es, en el final de estas tres actividades que tiene que hacer, ¿necesita volver?
Pensando en la arquitectura, esto debería volver a la decisión de la política de contrato que va a tomar una decisión de hecho, si se aprueba o no, ¿entiendes? Creo que es el reunion in the loop en la práctica, si estás pidiendo informaciones que aún no tienes, él te va a dar esas informaciones y tú vas y tomas la decisión.
¿Puedo pasar un poco la fila aquí, Carol? Sólo dar un ejemplo. Ahora estamos hablando de personas, pero podemos tener personas solucionando una parte y un agente de A solucionando otra parte, por ejemplo. y es bueno centralizar el retorno de estos ajustes o verificaciones para tomar la decisión.
es un punto único que incluso vuelve al orquestador, va a seguir el flujo de acuerdo con la respuesta.
Y ese punto único es independiente, si está siendo hecho por un humano manualmente o si tenemos un agente de acto que toma esa decisión para concluir la tarjeta. Entonces, a partir del momento en que hacemos el proceso de diseñar en el orquestador, cuando se apruebe, debería rodar política o debería ejecutar algún proceso de riesgo, ese flujo es independiente de quién lo está ejecutando.
Podría ser un agente humano o podría ser un agente de agua.
Quería hacer un pedido aquí, si va a cambiar la forma como las personas trabajan hoy, porque va a cambiar el tipo de actividad. Quería que nos fijáramos en eso con calma, Rafa. Habla con Eri. para que veamos cómo está la experiencia y si de repente montamos un material de onboarding para entrenar a estas personas que van a trabajar en estas nuevas tareas, ¿sí? Porque, solo para que no corramos el riesgo también de que ellas caigan en paracaídas y queden...
la curva de aprendizaje sea más alta. Entonces, creo que tenemos una oportunidad de disminuir esta curva de aprendizaje aquí, pensando cómo es hoy, cómo va a estar y dando este material de apoyo. Eso es importante, del portal de operaciones como un todo, ¿no es así? ¿Qué hay de feature? ¿Cómo navega? Es muy importante. Sí, es muy diferente del MDO, ¿no es así? Para mejorar, eso es bueno.
pero siempre cuando hacemos estas mudancias en operación, siempre hay un impacto y vemos a mucha gente, a veces, que ya estaba acostumbrada a hacer de un modo, con esta dificultad de hacer. Entonces, podemos acelerar esta curva de aprendizaje aquí del lado del diseño, trabajando en esta experiencia.
Voy a poner hasta cómo entiende el PMO, ¿ok, Carol? Porque de ahí voy a ver quién es el punto focal que... podríamos hacer estos entrenamientos, porque realmente estamos alineando con el equipo de formalización, comercial y crédito, pero es importante tener este entrenamiento allí. Sí, escuchamos a los consultores para montar las experiencias. Entonces, hicimos un proceso de escucha y de descubrimiento para garantizar que estamos cubriendo todo lo que hacen en el nuevo portal.
pero ahora necesitamos hacer la devolución. No creo que el diseño tenga que dar ese entrenamiento, creo que tenemos que coordinar con el equipo de operaciones, pero el diseño puede apoyar en el material de ese entrenamiento, con certeza.
Buen trabajo, Carol. Hay dos puntos más, Tati. Creo que Aurelio puede ayudarme. el casamiento de la arquitectura con los agentes de la fábrica. Hay un saldo, hemos hablado mucho sobre eso, creo que Aurelio ha hablado con el equipo, creo que sería bueno dar una actualizada sobre cuál es el plan.
A partir de ahora, cómo van a integrarse a la arquitectura nueva. Y sobre el de back-office, es donde tengo otro punto de interrogación. Hemos hablado mucho sobre cómo es lo que casa en nuestra arquitectura nueva. Tengo visto un trabajo bien isolado, inclusive en algunos momentos veo alguna sobreposición con la arquitectura pensada.
Quería preguntar cómo están pensando sobre esto y si están conversando sobre esto. Los agentes que ella tiene vamos a poder usarlos, pero todavía está en un periodo de prueba. Así que la idea es usarlos, pero para el final de Q3 los agentes de back-office.
y entonces ellos van a entrar haciendo el papel del equipo de formalización. Entonces, ahí hay la vistoría, ¿no? Entonces, y hay agentes que aún no han creado, que ya estamos levantando la mano. Sería interesante tener un agente para hacer eso y aquello.
Y entonces ella va añadiendo en su roadmap. Entonces, tuvimos un discurso en InPerson, y la idea es que tengamos algunos discursos recorrientes de aquí en adelante para ir acompañando y trazando las necesidades. Ahora a Aurélia. Puede ser una persona cumpliendo la tarea de decisión asistida o puede ser un agente haciendo aquella actividad. Lo que cambia es quién está dando la decisión. Si no pudiéramos, derivaría en una persona.
integración con X, por lo que es más fácil de conectar.
Incluso para ellos también, pero volviendo al punto del back-office, el martes tengo una conversación técnica para entender el flujo entero de solución del back-office con el equipo de Affective. Mucho por el hecho de que, por más que ellos estén haciendo muchas cosas, un punto de atención aquí es que ellos están construyendo este tipo de componentes que nosotros no usamos.
los componentes que están fuera de nuestro radar de utilización. Entonces, necesito mergullar un poco más en la solución técnica, porque no va a ser plug and play. Acabé de crear un agente de A aquí que hace tomar la decisión de biometría. No sé, ¿sólo plug aquí en la infraestructura nueva?
No, tiene un desarrollo, tiene un trabajo, tiene gobernanza. El punto es que tiene que ser el mismo de la decisión, por ejemplo, si estamos haciendo un modelo de decisión asistida que la gente está haciendo, mira, ¿cómo es que la gente está haciendo una decisión asistida de comprueba de la renta y la residencia?
Tiene que ser exactamente el mismo proceso en la oficina humana y exactamente el mismo proceso en la agencia de criado. Tiene que colectar información en el mismo lugar y tiene que escribir en el mismo lugar, ¿sabes? Si no tenemos esta centralización, cada uno tendrá información diferente para jugar cosas que deberían ser iguales.
Este riesgo de la gobernanza me parece importante de tratar. Pienso después en la manutención, en la gestión, porque... La gente de ahí es igual a cualquier otra regla, usted no construye y él tiene su propia vida y queda así para siempre, alguien tiene que eventualmente hacer manutenciones, cambiar de ofrecedor y así por delante. Yo también vi algunas cosas que me parecen que son...
Estamos duplicando, aprendiendo a construir algo que ya está funcionando bien en algún componente. Un ejemplo puede ser biometría o documentoscopía o algo así. Entonces, también tengo bastantes dudas aquí.
Creo que puede ser una pauta de aquí. Organizamos mejor las EIAs, yo llamo a Deca, yo llamo a María, y entonces nos alineamos con lo que estamos planeando. Y ahí, beleza, World Map es eso, lo voy a mantener aquí en el slide, porque no hice ningún slide, pero de ahí, Gabi, cualquier cosa se me complementa, ¿tá? Sergio viene trasiendo mucho la cuestión de...
si el cliente ya está en ese momento de decisión de solo seguir formalizando hasta el desembolso o si aún está decidiendo si él quiere esa propuesta o no. Y ahí, en esa frente, nos vemos... Dos grandes iniciativas allí, una más con el equipo de Acquisition, que es trabajar en Leadform, en la experiencia de, tal vez, hacer una simulación más simplificada y después una simulación más completa para tener la respuesta.
Leó es un asunto antiguo, pero vale la pena volver con él. Y la otra frente sería en el componente que ya tenemos de oferta. Entonces, ahí vemos una oportunidad de mejorar la forma en que presentamos al cliente, muy alineado con Paula, de cosas que pueden traer allí.
más clareza para el cliente tomar esa decisión. Y una de ellas es la calculadora que hablamos, un simulador que el cliente puede simular en la tela de oferta, por el valor del tiempo, la parcela, la taxa, lo que haga más sentido para él. Hablando con el equipo de Miriam, yo pensaba que estaban 100% listos para ello, pero no lo son. Así que tendrían un esfuerzo para desarrollarlo. Mi punto aquí es, este es un tema que deberíamos mirar ahora en Q3.
¿O es un tema que podríamos dejar más adelante, después de la migración de la arquitectura? En fin, quería entender el grado. Gabi, no sé si quieres complementarme con algún punto. Creo que eso es todo, Tati. Hemos recibido estas provocaciones y creo que hacen total sentido. Podemos dar al cliente más libertad cuando quiera simular. Necesitamos pedirle un montón de información, así que es una calculadora.
un poco de simulación para que él tenga una idea de cómo su operación estaría. Y creo que la idea aquí también es entender los tiempos y los movimientos de estas cosas. Como comentó Tati, el equipo de Pricing aún no está 100% listo para esto. Y nosotros también no, lo que hemos construido es una oferta más asertiva para el cliente.
Pero, por lo que yo y Tati conversamos ayer y por las conversaciones que hemos tenido, creo que de repente este tema podría ser una evolución de lo que hemos construido. Todo lo que construimos ahora es basado en el uso de componentes, en la reutilización, en estrellas más agnósticas. Así que creo que nada nos impide seguir el camino que ya tenemos programado. En paralelo vamos con la ayuda del diseño.
entendiendo el comportamiento del cliente, lo que podríamos poner en el aire, haciendo benching con otros jugadores, y así podríamos ser una evolución de lo que hemos construido hoy. Y así llegamos a un modelo que el cliente tiene. una etapa de descubierta, que es aquella etapa en la que no necesariamente vamos a pedir un montón de información para él, pero que él ya puede simular y entender cómo funciona la operación. Y después, a partir del momento en el que está engañado, sí.
Entraríamos con pedidos para conocer quién es ese cliente para poder dar una oferta más asertiva a él. Solo quería complementar que esta solución podría no ser sólo para el cliente en la oferta, sino también para un agente o un equipo comercial en el portal de operación.
Creo que esto no tiene que arruinar nuestra vida en este foro. Concordo con Framework, para mí son dos discusiones diferentes, pero que tal vez tengan que atacar el mismo problema. Hay una parte que es antes del... La parte de oferta y la parte de pos-oferta. Creo que tenemos que concentrarnos, por lo menos por ahora, en este grupo aquí, en la pos-oferta, si no vamos a estar malucos aquí hablando de Leadform.
En la oferta posterior, creo que ya tenemos un test que está sucediendo, incluso sin saberlo, que es el agente de Sales. él ya está viviendo con esa dor, y yo nunca veo a Dekker reclamando de esa dor, de lo que usted dijo ahora, de que Pricing no está todavía...
capaz de hacer escenarios diferentes de simulación. Así que creo que vale la pena cambiar bastante antes de hacer esto un problema, de hecho, porque Sergio dijo que es un problema. Sí, es un problema, pero sí, creo que es bueno tomar los datos de... conversacional para de facto ver qué es la limitación de la calculadora actual, del pricing actual, para ver dónde podemos actuar y si deberíamos actuar. Yo pensé sobre eso, porque eso ya está sucediendo. Incluso hay una métrica de...
uno de sus milestones es convencimiento. Entonces, él está intentando convencer, que es lo que estamos hablando. En el fonil del cliente, que tiene ahí awareness, consideración, conversión, él está intentando transformar una consideración en conversión, él está intentando hacer eso.
Y es en ese momento que él está pasando de la etapa de consideración, es el momento que él llama de convencimiento. Y en eso él está accesando la herramienta de calculador, él está haciendo simulación diferente, él va adaptando. Creo que vale la pena un discurso para ver qué es la limitación de esta calculadora y qué deberíamos hacer de diferente.
Yo iba a comentar un poco de eso, porque un poco de este tipo de test ya fue hecho en el pasado. Ya tuvimos un simulador pre-lidiforme con taxa fixa y condiciones muy específicas. Creo que es un significado que no podríamos probar de nuevo. que avanzó con un simulador que es basado en Range, estoy trasladando el histórico de ROME, en ROME sé que ya hubo eso, un simulador poco asertivo, taxa mínima, en el topo de la jornada.
Después un simulador con range en la experiencia hasta evoluir para una propuesta que es una simulación más asertiva, que es una condición más final para el cliente. Esto fue testado y creo que el aprendizaje que se tuvo de este test que se realizó no fue el mejor camino. Creo que solo tendría cuidado de no hacer exactamente igual a lo que hicimos en el pasado.
Porque si no, probablemente repetiremos el mismo resultado, ¿sabes? Creo que la experiencia de hoy evolucionó, pasó por esta fase y no quedó por este modelo, ¿sabes? Y creo que pedía ser datos mínimos para capturar quién es el cliente o algo así. No sé si eso era necesario para Price, y tal vez esa sea una limitación que...
que hay hoy en la plataforma, o si hay alguna otra cosa. Pero en el pasado ya rodamos eso, la plataforma es bien flexible. En mi experiencia aquí, nunca tuve mucha restricción en Xamaprise. Voy a traer un poco de contexto también, el problema no está imprescindible
Esto está en la modelación de crédito, en la modelación del negocio, ¿sabes? Dado que solté el CPF en la placa del cliente, ¿cómo puedo crear un rango de taxa de juro para calcular? Y ahí es, yo tengo un mínimo de información para calcular este proceso y brincar con estas estructuras.
Entonces... Pero por eso... No, estamos súper alineados aquí. Estoy tratando de separar las discusiones de lo que es una discusión pre-oferta y una discusión pos-oferta. Porque hay un pos-oferta, quiero tener flexibilidad para hacer escenarios diferentes con los datos que tengo. Pero ya estoy hablando de datos ya preenchidos, tengo mucha información.
Aquí yo creo que no tenemos limitación, ese es mi punto. Pero aquí también estábamos trabajando en un mundo en el que el cliente no está convencido. Entonces aún tienes el mismo problema, pero ya tienes la capacidad para lidiar con eso, porque ya has pedido un montón de información.
Y creo que ese es nuestro mundo en este grupo, eso es lo que estoy tratando de no arruinar. Entonces, concuerdo con ti, que deberíamos estar aprendiendo mucho más sobre la oferta pre-comprada. Vamos a evolucionar en el funil del cliente antes de pedir 15 informaciones. Y yo intentaría atacar esto en una lógica conversacional, hasta para no atacar el punto que Ronaldo estaba hablando.
Vamos a hacer más de lo mismo, vamos a crear simulador por tela, va a ser un negocio horrible yo creo, difícilmente vamos a conseguir llegar a una solución legal en tela, entonces yo creo que voy a intentar... en mi opinión, se convirtió en una discusión de agente de creación de lead y vamos a entrar en una discusión de acquisición yo solo estaba tratando de separar las cosas de la arquitectura de la BIU, creo que es mucho más después de la oferta
son dos problemas separados aquí. Aquí yo tengo una oferta, una oferta que de cierta forma es precisa, con la información que yo tengo en aquel momento, y es eso que deberíamos enfocarnos. Yo creo que no deberíamos estar mirando para ese momento, bien, terminamos esa discusión que tuvimos en el monógrafo con Sergio sobre ese punto, y trajimos esa idea, pero no es para que paremos todo lo que estamos haciendo para hacer lo que Sergio dijo allí, ¿sabe?
porque si no, tenemos un objetivo claro que estábamos hablando si eso se convirtió en algo... ¡Estoy loco, no tenía que hablar! ¿Qué? ¿Hablaron por mí? Gracias, Aurelio te mando un gracias, manda un adreso gracias, me manda un imparcial pero... El punto es, si esto se convierte en una prioridad, lo primero que sucederá es que se convierta en un monográfico para discutir. Así que, gente, no se fijen en ese punto de... Claro, pero es de alinear eso mismo. La gente trajo la foto para ver, como...
En nuestra opinión, no es para mirar ahora, pero estamos alineados, ¿no es así?
Sí, exactamente. Lo trajimos aquí para decir que la idea no va a mezclarse con este tema. Este equipo sigue mirando esta priorización. Y si es el caso, abrimos otro capítulo, no sé si es este equipo aquí, para poder tocar esta cuestión de este simulador. Nadie dijo aquí que vamos a arreglar esta priorización, por lo contrario, creo que el alineamiento aquí era justamente este.
Creo que después podemos hablar un poco más, si es el caso, pero la idea es justamente no hacer igual a lo que se hizo antes. Porque hoy tenemos otras herramientas, otros tipos de interacción con los clientes que antes no teníamos. Toda esta parte de agentes, conversacionales y todo eso, creo que la idea sería ir mucho más por este camino que algo allí.
Pero bueno, creo que aquí era más para alinear, que este equipo sigue enfocándose en esto. Y si es así, abrimos otro capítulo para poder hablar de este simulador.
Sólo voy a completar con un punto de atención, hoy estamos muy amarrados porque el pricing puede ser llamado a cualquier momento, pero hoy la estructura de pricing depende de los modelos de Scorja que hayan rodado, de consulta BASEN ya te sido feita y todo más, y acho que tenemos oportunidad de mexer en todo eso. Pero para el modelo consulta BASEN rodar, nos acabamos pidiendo un montón de cosas, datos cadastrales y así por delante en el topo de funil.
que no es bueno para esta experiencia, cuando el cliente no está engajado y así por delante, pero es algo que está amarrado por la basura y el modelo. Tenemos que cambiar todo. la forma de pensar el crédito, la fuente de datos, para poder cambiar cualquier cosa en la jornada.
Así que vamos tratando después, como Gaby ha dicho, el foco aquí es traer nuevos superficies, seguir el plan, traer nuevos superficies para la nueva arquitectura y en Q3 comenzar un roll-out más. Hace poco, pero hay un último tópico de top-up. Hicimos varias conversaciones sobre la priorización del equipo de estructuración y reestructuración.
Nosotros pensamos que sería genial traer a la nueva arquitectura los perfiles de Topap. ¿Amanda está por ahí? Está bien, Tati. El foco en junio será la reestructuración y refinanciamiento del CCB Filhote. Entonces, la segunda fecha comenzaremos con este tema.
priorizado, parte de aditivo continúa hasta el final de julio, pero vamos a enfocar más en refinanciamiento. Estamos trabajando en la adaptación, biometría, confirmación. con información de pagamento. Y vamos a pujar débitos vehiculares a partir de la semana que viene también, que es en torno de casi 15% dentro de los startups.
La idea es comenzar aquí, y luego tendremos una evolución en Q3 con el equipo de User Assets. ¡Hasta luego, Tati! para ahora, y ahí a gente manteve la, porque es bien esto que Amanda trozo. Para atender el plazo de Q2, la idea es hacer algo más simplificado aquí para esta experiencia de débitos, pero después con el team de user assets, a gente evoluye para una solución más robusta.
Todavía no sabemos cuál es, pero cuando lo tengamos, lo traemos aquí, ¿vale? Probablemente la semana que viene, ¿no, Amanda? Sí, la semana que viene. Propósito 2. Hay migración de top-up en una versión CCB-muy, garantidor, cambio de data de vencimiento en la esfera actual, pero atendiendo CCB-muy, y Corner Cases, que estamos llamando, que sería Renda Residencia.
y VISTORIA, el pedido de documentación extra. ¿Dúvidas?
Muy bien. Lucas, creo que aquí es importante, solo para... a Gabriela creo que ya salió, también era importante dejar bien alineada con ella, entonces hay perfiles allí menores que no entran en Q2, pero entran... en la secuencia de top-up en Q3. Decidimos priorizar débitos versus garantidor. ¿Qué es un top-up? Hablamos de eso, ¿no? ¿El top-up del garantidor en el primer loan? ¿Es eso? ¿Es un top-up que ya tiene un garantidor?
que fue hecha con CCB-MAM y que tiene garantidor, que sería este perfil. ¿Y qué es la implicación aquí para tener que hacer esto como una etapa...? ¿Diferente? ¿Es porque tienes un contrato adicional que tienes que hacer? Sí, en realidad tienes que coleccionar los datos de este garantizador, biometría, hay algunas cosas.
y asignatura también.
que ya está dentro de casa. Lo máximo que yo tengo que hacer es la aprobación de alguna cosa, tipo biometría para probar que la persona...
Y si es un topap, ¿él ya tenía el garantidor antes? Si es una nueva persona, no considero TOPAP, entonces. Si, entonces es como un nuevo contrato, con una nueva garantía, un nuevo garantidor. Pero si es un TOPAP, es un TOPAP de un contrato ya existente, que podía tener un garantidor o no.
Y la biometría, en el caso de un garantista, creo que es importante la biometría, como ha dicho Aurelio, porque el garantista también tiene que tener la ciencia y la asignatura del contrato de POPAP.
Estoy sintiendo falta un poco de ese aprofundamiento en estos casos de uso. Creo que estamos hablando de los casos de uso aquí, pero no tenemos tanta certeza. qué es, qué es lo que necesitamos pedir, cómo vamos a seguir. Entonces, antes de hablar de la implementación de Corner Cases aquí y otros casos de uso, necesitamos entender
cómo tratar estos corner cases, cómo hacer reaprovechamiento de documentos. Aquí es aquel papo que se estaba puchando, de cómo hacer reaprovechamiento de documentos, cuáles políticas vamos a tener para documentos muy antiguos, porque tenemos que considerar que hay personas que tienen un contrato con nosotros desde hace mucho tiempo.
si podemos obtener documentos de otras DEUs o simulaciones que él hizo, en fin. Creo que necesitamos un descubrimiento más completo antes de hablar de la implementación.
por padrón, cualquier cliente interno, en día,
Y vamos a tratar las excepciones, que son algunos córneres en sí. Entonces, es la premisa que deberíamos tratar siempre con clientelógicos, o sea, no deberíamos pedir nada. Al máximo, dividir para aportar valor y pedir asignatura de compra. Entiendo, estamos alineados. Es que a veces el documento está antiguo, ¿ok? Y aquí entra la parte de André de política, para que entendamos cuánto podemos reaprovechar los datos que la persona ya mandó.
Casi todo, pero miramos con más detalle, creo que es importante. el personal de André también, y cuál el camino que está tomando cada frente, ¿tá?
¿Hay otro slide? Hay las entregas principales, entonces, reestructuración, refinanciamiento, y eso va a ser con definición de la política también, El formato que va a ser atendido en la paralizabilidad. Desenvolvimiento del auto servicio, que hablamos ahora de debitos vehiculares Q2. El portal de operaciones tiene visualización del contrato. Y hay un punto también que no sé...
que podemos entrar aquí, pero el flujo para el consultor. Tati me preguntó ayer también sobre eso. ¿Cómo podríamos hacer este flujo de, no sé si es fallback o refluxo, pero en algún caso encaminar? que no consiguió servir en la jornada, encaminamos al consultor cómo lo haríamos, considerando que era un arranjo de CCB-MAM. Entonces, hoy cualquier formato...
no atendería al consultor con CCB-MAY, necesitaría algún desarrollo, alguna adaptación. Y no sé si ha dado tiempo de ser alineada con Zé, el impacto aquí en Originação, porque creo que podemos ir en un camino de descartar desde que no sea un alto impacto.
porque así podemos evitar un esfuerzo temporario de tener que crear un poco de fallback. Sí, en cuales casos. Incluso dije a José esta semana, está en su radar también. Esa es la volumetría, ¿ok? Bueno, entonces vamos a organizar para la semana que viene para traer estas volumetrías, los use cases, y nos definimos aquí si necesitamos un fallback o si es ok descartarnos. Y ahí, Zé, creo que podemos sumar con un tema general del fallback que ya tenemos hoy.
la planta que está impactando la originación. Tati, la semana que viene presentaré la experiencia también, que no va a dar tiempo. Está bien. Bien. Ah, está bien, lo sé. Bien. Entonces, nos dejamos para la semana que viene. Una última cosa, Tati. Le pedí a Leo que se alinee contigo, creo que hoy tenéis un discurso, de traer los datos de Acquisition aquí. Vamos a combinar para el próximo, al menos una vez cada 15 días, él traer cómo está el progreso que estamos caminando.
del lado de adquisición también, ¿tá? y luego traemos el roadmap para ustedes, más genérico, de todo el mundo. ¡Cierto! ¡Muy bien! Gracias a todos. ¡Buen fin de semana! Chao, chao.

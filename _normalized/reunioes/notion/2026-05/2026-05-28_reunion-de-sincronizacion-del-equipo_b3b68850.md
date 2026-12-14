---
title: Reunión de Sincronización del Equipo ‣
date: 2026-05-28
datetime_madrid: "2026-05-28 15:05"
datetime_brt: "2026-05-28 10:05"
source: notion-meeting-notes
notion_page_id: 36eed3be185b80d89703d094b3b68850
notion_url: "https://app.notion.com/p/36eed3be185b80d89703d094b3b68850"
series: "[Orchestration] Daily"
type: Daily
language: ES
topics: [Orquestração, Nova esteira, AutoEquity]
people: [Renato, Mateus]
has_summary: true
has_transcript: true
transcript_words: 2069
raw: _raw/reunioes/2026-05-28_reunion-de-sincronizacion-del-equipo/notion-b3b68850.md
raw_id: reu-2026-05-28-reunion-de-sincronizacion-del-equipo
---

# Reunión de Sincronización del Equipo ‣

## Resumo

### Acción Items
- [ ] Marcelino finalizar corrección de vulnerabilidades en aplicación Sengrab
- [ ] Mari finalizar spike de tarea del Hub, solicitar ayuda a Mateo cuando esté listo
- [ ] Mari actualizar PRs del error 401 en Code Review
- [ ] Mateus finalizar tres tareas pendientes, objetivo para hoy
- [ ] Mateus validar propagación del clan en Stage y resolver bug encontrado
- [ ] Vini crear servicios Auto Act Loans y Proposal para ajustes de cartones, objetivo fin del día
- [ ] Tati compartir información de pageviews con Dani
- [ ] Tati alinear con Gaby para llamada sobre cartones el lunes o martes
- [ ] Marcelino liderar mapeo de nuevos componentes (vistoria, renda, residencia) con el equipo
- [ ] Equipo agendar conversación con ELs de otras escuelas y Aurelio sobre evolución de componentes
- [ ] Renato y Marcelino revisar discusiones abiertas sobre dependencias entre orquestador y Lape
### Actualizaciones del Equipo
- **Marcelino**: Trabajando en deuda técnica para corregir \~5 vulnerabilidades en aplicación Sengrab, mayormente dependencias transitivas de Spring Boot que requieren fix de versión de patch
- **Mari**: Trabajando en spike de tarea del Hub (no finalizado), solicitará ayuda a Mateo más tarde; actualizando PRs del error 401 en Code Review en paralelo
- **Mateus**: Múltiples PRs en Code Review recibiendo respuestas del bot de Aurelio; última PR de implementación de segmento en redes de video lista para pruebas en Stage; documentación pendiente
- **Renato**: Validando propagación del clan en Stage, encontró un bug y envió PR para revisión, objetivo finalizar mañana
### Prioridad: Iniciativa de Cartones
- André contactó sobre migración urgente a nuevo recurso de LAPTA que ya fue adoptado anoche por otro equipo
- **Cambio crítico**: Equipo necesita dejar de escribir en ubicación actual y comenzar a escribir en nuevo punto de Lua Application
- **Impacto**: Implementación actual no funciona más con la integración esperada por Credit Card; ajuste necesario para restaurar integración funcional
- Afecta solo a leads que pasan por planta en momento de post-alteración; leads generados hasta ahora llegarán sin cartón aunque hayan seleccionado cartón
- **Decisión**: Posponer deployment de cartones hasta lunes/martes para permitir pruebas adecuadas después de que otro equipo complete su rollout
- Dos atributos afectados: opt-in y elegibilidad que se guardan en LAPTA
### Mapeo de Nuevos Componentes
- Otras escuelas evolucionando componentes de vistoria, renda y residencia; orquestador también necesita moverse
- **Deadline**: Final de Q2
- Ayer se realizó sesión de mapeo inicial, pero falta trabajo más profundo
- Marcelino asignado para liderar esfuerzo de mapeo con equipo
- Necesidad de entender cuándo crear nuevos pasos y habilitar tareas de usuario basadas en respuesta de política
- Reflujo se tratará en segundo momento
### Deuda Técnica y Dependencias
- Discusión sobre múltiples temas de cruces en Lape con dependencia y reestructuración que pueden estar trabando otros equipos
- Renato creó drafts iniciales de discusiones que necesitan explorarse más
- Tati agendó reunión con equipo de estructura y reestructuración para alineamiento
- Preocupación sobre quebrar algo en nueva aplicación debido a ajustes de dependencias necesarios
### Otros Updates
- **Pageviews**: Otati trabajando en pageviews, no eventos de click en widgets específicos
- **OTP**: Desplegando a producción ahora; flujo actual actualizando información de CLEM correctamente
- **Eventos y Hub**: Mateus finalizando eventos y Hub; Hub ya comenzó a evolucionar
- **Estado del equipo**: Renan debía volver hoy pero probablemente volverá próxima semana después de cirugía; Renato ayudando en cobertura

## Transcrição

¡Chau! Y la idea es... Anotando todo para ayudarte. La idea es traer los insights y compartirlo en los próximos All Hands. Muy bien. ¿Vamos a comenzar desde?
¿Quién puso el borde? ¿Marcelino ya consiguió situarse? ¿O va a situarse aquí? Más o menos, yo tengo la duvida. Bueno, te colocamos en la misma parte.
Bueno, vamos a comenzar por mí entonces. Entonces, me costó este débito técnico aquí para corregir las... Vulnerabilidades apuntadas en la aplicación, el Sengrab, tenemos cerca de 5 allí, y buena parte, en realidad casi todas son transitivas, entonces son libres, que son dependencias, son...
dependencias transitivas de Spring Boot, entonces hay que arreglar y fijar una versión de patch. Estoy haciendo algunos test aquí para ver si... si el build funciona bien, pero eso es todo, hasta la próxima, ¡Mari!
Buenos días. Puse el spike de la tarea del Hub. Estuve trabajando en ella y no conseguí finalizar. Mateo, si puedes ayudarme después, más tarde, a la hora en que ya haya avanzado más para mostrarte también lo que ya conseguí hacer. Y en paralelo, estoy actualizando los PRs del error 401 que está en CodeReview conforme los PRs van subiendo, ¿no?
Chao.
Disculpe, lo dividí en varios pedazos pequeños y en paralelo lo estoy haciendo también. Y es eso. Adiós.
Tengo algunas en CodeReview, el bot de Aurelio está respondiendo bien, yo también estoy escuchando a lo que está respondiendo. Pero es bueno que emergió la última PR de la implementación del segmento en las redes de video. Disculpa, está en la última PR, ¿no? Entonces, voy a probar más a fondo también, integrando en Stage y tal. Y creo que es eso, creo que el core ya está todo en Code Review, después es más documentación, es como funciona.
Y ahí, Otati, lo que está yendo es más los pageviews, no es eventos de click en cada widget específicamente, ¿está bien? Esos eventos de Figma, podemos conversar aquí si queremos dar más detalles. Sí, vamos a marcar, después cuando tengas todo, pásame porque tenemos que compartirlo con Dani.
Adiós. Adiós. Adiós. Adiós.
¿Renato? Disculpa, solo una pregunta, Mateus. ¿Hay muchas cosas que faltan? ¿O son estos que están en la pared? Solo falta este que está a la izquierda. Básicamente estos tres pies. ¿Tienes expectativas de terminar esta semana o no? Sí, sí. Está bien para hoy, tal vez.
La propagación del clan, la estoy validando en Stage, encontré un bug y mandé una PR si pudieran avaliarlo. y la idea es terminar esto en la parte de mañana.
Bueno, terminado. Creo que pasé por todos, ¿no? ¿Algún otro punto del board, gente?
Sobre el board, André hoy me procuró para hablar sobre la iniciativa de cartones. Ayer, durante la noche, ellos adoptaron el nuevo recurso de la LAPTA. Entonces, ellos ya hicieron la migración. Hoy por la mañana, ellos se conectaron y ya pasaron algunos casos para validar.
el flujo en producción, por lo que ahora también necesitamos hacer esta adopción. Esa es la prioridad, pero son ajustes puntuales. Básicamente vamos a dejar de escribir en un lugar y pasar a escribir en otro punto de la Lua Application. Ya le hicieron la operación para que le ofrezcara el crédito.
Exacto, ya hicieron el ajuste.
¿Mudó? Hicieron una PR antes de eso. Ya cambió, ¿verdad? Entonces nuestra implementación simplemente va a llegar allí y no va a ser reconocida como cartón.
Eso, si no necesitamos el ajuste. En realidad es así. Creo que necesitamos entender si hay algún ajuste de nuestro lado, Vini. Porque, en teoría, es el componente de crédito que hace esto, ¿no?
Llamamos al componente de credicard y él actualiza la API con las informaciones, si el cliente aceptó o no. No, son dos atributos que nos salvamos, tiene un opt-in que también ahora tiene un campo específico allí en este nuevo sub-recurso de Alap, y también la pre-legibilidad que rescatamos del output de AC. En realidad son los dos, tanto nosotros como ellos que escriben en Alap.
¡Bueno!
¡Gracias por ver el video! ¿Este comportamiento? ¿Cuál es el impacto? El impacto es que de la forma en que está hoy, no funciona. Hoy no estamos más adherentes a la integración esperada por Credit Card. Entonces necesitamos hacer este ajuste para volver a tener una integración final. Es mejor, porque ellos van a querer que quede igual para subir, ¿no? Exactamente. ¿Qué te priorizarías?
Puse este Débito Técnico aquí, ¿de acuerdo? Lo puse ayer a las 5 de la tarde. Así que creo que se puede volver a cogerlo aquí y dar más prioridades para ese cartón. Está bien, Christian.
que afecta solamente a los lápices que pasan por la planta.
en el momento de la post-alteración, o sea, todo lo que fue hasta este momento generado va a llegar al final sin cartón, aunque la persona haya seleccionado cartón. Así que solo para establecer una base de expectativas. Perfecto. No sé si hace sentido, pero podría pujar eso de ahí. No sé qué más hay de prioritario. Aún no pujé test allí. Porque ahí necesitaría pararte, amigo.
¡Po! ¡Po! ¡Se que sabe! Ese depto técnico aquí, yo estoy avaliando si hace sentido, porque estoy con miedo de quebrar algo en la nueva aplicación, debido a las... las dependencias que necesitan ser ajustadas. Entonces, inclusive, yo ya iba a tener, tal vez, pujar a Renato, pujar a alguien para ver si...
Realmente hace sentido, pero si tú quieres, puedes tocarlo. O si quieres, me puedes enviar un printout. También hay cartones, ¿no? Lo que yo le sugeriría, Marcelino, es que tenemos un montón de temas de cruces en el lápiz, con dependencia, estructuración, reestructuración. Hay algunos temas que también...
que podemos estar trabando a algún equipo, ¿sabes? Yo sugeriría, tal vez, que nos sentáramos y comenzáramos a ver estos casos, ¿sabes? No hay una gira específica para eso. Estas son las dependencias que tenemos como orquestador y lape para la evolución de la escena. Entendido. Pei, ¿tienes las discusiones abiertas?
Creé unos drafts, drafts de drafts de drafts, así que es muy resumido allí, creo que podemos empezar a explorar un poco más ellas. Creo que vale la pena separar el esfuerzo en ese punto.
Y queriendo o no, creo que la inseguridad es importante, pero...
Ya estamos conviviendo, ¿no es así? Yo te he puesto una agenda ahora, Renato, con el equipo de estructura y reestructuración, de alineamiento, en realidad. Aún no está tan claro qué es lo que priorizan y si van a cruzar con algo de otra escuadra. Creo que va a ayudar aquí en la organización.
Y entendemos que necesitamos hacer algo de nuestro lado. Bueno, este es un tema que estructura y reestructura. Estamos bien, en cuestión técnica, en cuestión de... De otra situación estábamos así, ¿no? Creo que va a ser muy bueno. Estoy intentando organizarlo, ¿vale? Te lo puse. Ronaldo está ahí, pero... Renan no volvió, ¿no?
Creo que Marcelo no sabe, hizo la cirugía de los huesos y ahora está de licencia. Debería volver hoy, pero creo que volverá la semana que viene. Renato está ayudándome en la cubrida y Marcelino, volviendo, también te envolveré más en algunas cosas, ¿ok? Bien. Creo que terminamos el board, pero para que Marcelino también quede en la misma página, ayer pusimos un refinamiento, no fue ni un refinamiento, fue más un mapeamiento.
Así que las otras escuelas están evolucionando para traer los otros componentes de vistoría, la renda, la residencia, y nosotros también vamos a tener que mover el orquestador. Y no paramos para hacer ese mapeamiento, de qué es lo que necesitamos hacer y cuál es el esfuerzo. Y tenemos que estar listos para el final de Q2. Así que comenzamos a hacer ese ejercicio de mapeamiento.
Y mi duda para el equipo es si tenemos que hacer otra agenda de esto, probablemente, ¿no?
¿No debí salir antes? Probablemente ayer no tuvieron tiempo para mapear todo. ¿Cómo evolucionaron ustedes? No mapeamos. Sí, fue más de una conversación. Sería el cadastro de nuevos pasos, ¿no? Tal vez así, Renato está lleno de cosas. Marcelino, si pudieras liderar esta frente de mapeamiento aquí con el equipo, creo que sería genial.
La línea entre ustedes, cuando piensan que es mejor juntarse para no atrapar las otras cosas, si es mejor la segunda, no hay problema. Creo que todavía debe estar en tiempo. O si ustedes dicen, no, Tati, es mejor mirarnos hoy, estoy preocupada. La idea es que mafiamos esto y llamemos a una conversación con los ELs de las otras escuelas, con Aurelio también.
Y si se alinean, se organizan. y continuar el proceso, es de lo que hablamos antes con Ronaldo.
¿Aquellos de historia, que hacen aquella historia automática?
En la práctica necesitamos entender cuándo crear estos pasos y hacer que el orquestador, dependiendo de una respuesta de política, habilite una tarea de usuario. evolucionar los escenarios que tenemos hoy que acabamos de descartar, pero ahora vamos a empezar a tener, y es bueno que mapeemos todos los escenarios, vamos a empezar a tener tareas de usuario.
Y todavía sin reflujo, ¿verdad? El reflujo lo trataremos en un segundo momento.
Un saludo.
Combinado, lo noté aquí para mirar también. Entonces, esa de ahí y la cuestión de las discusiones. Allí algunos puntos, pero yo voy a marcar un papo para nosotros, creo que hace más sentido. Ah, bueno. Tengo un poco de duda sobre la de OTP. Tengo que entender mejor cómo quedó. OTP estamos subiendo ahora en producción.
El flujo actual ya está actualizando las informaciones de CLEM. Es que lo primero que vi en el histórico, que estaba siendo usado una versión de Persson sin patch, no necesitaba un patch de Clean, me pareció extraño eso. Porque había visto que había una pérdida de datos cuando cambiábamos, ¿verdad? Sí, eso fue resolvido. Si quieres entrar más en detalle, puedo explicarlo. Ah, bien.
Vale, solo quería entender más o menos cómo funciona para no perder el contexto. Bueno.
Gente, sólo una cosa más antes de que terminemos. Ovini, esta historia de los cartones, ¿Tienes una noción de esfuerzo o no? Tengo. Tendremos que crear dos servicios, el Auto Act Loans y el Proposal, pero son ajustes puntuales. Creo que hasta el fin de la tarde estarán con los pies abiertos. Acabé de recibir una mensaje de Ronaldo que sólo estoy viendo ahora, que parece que quieren rolar cartones hoy.
Pero entonces, cualquier cosa, nos llamamos mañana. Entonces, lo probamos con calma. Yo solo voy a llamar a Gaby, si es para que nos llamemos también. Pero tal vez sea mejor que nos llamemos en la segunda. Deja que ellos se llamen primero. Vemos que ha salido bien, no sé.
y luego nos llamamos en la segunda, ¿qué piensan? Bien, entonces voy a alinear para que nos llamemos en la segunda. Y en la primera y en la segunda confirmaré con ustedes antes de... La importancia es que todas las alteraciones de cartón serán responsables. Debe haber gente de la cadena. Creo que tal vez ellos han evaluado los impactos para eso.
Porque si nos reactivamos en este momento, perderemos el tiempo desde mi punto de vista.
Está bien si nos empujamos, pero los próximos tienen que estar mapeados, porque hay dos escaleras sudando. Sí, pero estoy preocupada por eso. ¿Hemos tenido lidios con cartones entrando? O nunca habíamos conectado cartones en la tela nueva. Sí, hubo dos que funcionaron. No, pero no conectamos. No, no conectamos en nuestra. No, no conectamos en nuestra, solo testamos.
¿Está? Bien. Ya está, gente. Marcelino, si quieres agregar algo más. Mi agenda está un poco caótica, pero vamos a arreglarlo, vamos a hablar así, cualquier cosa. Pero creo que se dio para dar un gran general aquí, ¿verdad? Sí, es verdad. También te marqué en la tabla de nuestra escuela de planning de la semana.
Muy bien, gracias. El foco ahora es la cuestión de los componentes que están volviendo, que vamos a tener que reconectar y ver las discusiones abiertas. Creo que tenemos que estar más seguros de lo que necesitamos hacer también, pero hablando de Roadmap,
Tenemos la parte de Matheus que está terminando los eventos y la Hub, de que ya empezamos a evolucionar en la Hub. Los cartones ya los estoy considerando concluidos, ya los divulgué para todo el mundo. Fechou gente Bom dia aí Tchau, Tchau. Bom dia até mais.

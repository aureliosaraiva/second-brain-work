---
title: "Reunión de Equipo: Desarrollo con IA y Gestión de Clientes ‣"
date: 2026-05-26
datetime_madrid: "2026-05-26 15:11"
datetime_brt: "2026-05-26 10:11"
source: notion-meeting-notes
notion_page_id: 36ced3be185b809ea9cbc35e2358c74c
notion_url: "https://app.notion.com/p/36ced3be185b809ea9cbc35e2358c74c"
series: Avulsa
type: Alinhamento
language: ES
topics: [IA & Agentes, Top-up & CCB-Mãe, Nova esteira, Contratos]
people: [Renato]
has_summary: true
has_transcript: true
transcript_words: 2320
raw: _raw/reunioes/2026-05-26_reunion-de-equipo-desarrollo-con-ia-y-gestion-de-clientes/notion-2358c74c.md
raw_id: reu-2026-05-26-reunion-de-equipo-desarrollo-con-ia-y-ge
---

# Reunión de Equipo: Desarrollo con IA y Gestión de Clientes ‣

## Resumo

### Acciones Pendientes
- [ ] Pasar resultados de la ejecución del plan propuesto en Cloud
- [ ] Renato enviar los estatus que estarán en la primera entrega (estatus de cliente de LAP, previsto, inicial y final)
- [ ] Crear historia en Jira para CCB-MAME y organizar refinamiento rápido con el equipo
- [ ] Marcar reunión al final del día para organizar tema de CCB-MAME
- [ ] Reunión mañana a las 2pm con el equipo
- [ ] Revisar comentario de Natan sobre distinción entre IK interno y externo
- [ ] Validar con Vitinho los estatus que se mostrarán al cliente en primera entrega
- [ ] Compartir Figma con Vitinho para revisión pantalla por pantalla de status y feedbacks
- [ ] Agendar nuevo refinamiento con Vitinho después del regreso de Raúl
- [ ] Tomar lista con Enrique sobre campos a liberar en la API
- [ ] Contactar cliente para obtener feedback sobre autoservicio
### Desarrollo Asistido por IA y Límites de WIP
- El desarrollo asistido por IA ha cambiado el concepto de límite de WIP tradicional de SCRUM, permitiendo paralelizar mucho más el trabajo
- Se propone limitar el WIP a nivel de historia o épico, no a nivel de tareas individuales
- Recomendación práctica: comenzar con 2 tareas por desarrollador, potencialmente aumentar a 3 con mayor madurez del proceso
- El contexto debe mantenerse enfocado en la entrega final (el propósito), aunque se trabaje en múltiples tareas simultáneamente
- Con IA es posible agrupar tareas más grandes (ejemplo: trabajo de una semana vs un día) porque es más fácil de gestionar
### Code Review como Cuello de Botella
- Code Review se ha identificado como el nuevo punto de bloqueo cuando se desarrolla con IA
- PRs grandes (30 archivos diferentes) son complejos de revisar y generan problemas de gargalo
- Propuesta: implementar límites de WIP específicamente en la etapa de Code Review para garantizar flujo adecuado
### Comunicación con Cliente y Estatus
- Cliente llegó a la etapa el día 22 pero solo apareció tendencia para asignatura el día 25 (acceso a pantalla de contrato)
- Estrategia acordada: compartir con Vitinho (punto focal) cuáles estatus estarán disponibles en la primera entrega, cuidando el lenguaje usado
- Se compartirá Figma con propuesta de Raúl para revisión de status y feedbacks pantalla por pantalla
- Después de validación con cliente, se hará nuevo refinamiento con Raúl
- Equipo seguirá el proceso de autoservicio que cliente ya está realizando en cadena actual, también en la nueva versión
### Implementación Técnica: CCB-MAME y Contratos
- Se necesita mover información a Lapi para CCB-MAME
- Pendiente distinguir entre IK interno e IK externo según comentario de Natan
- Lapi necesita almacenar información de política que retorna datos de débitos del cliente, multa y otras informaciones
- Preocupaciones técnicas identificadas:
	- Cómo calcular el valor de desembolso del cliente en Contracts
	- Operacionalización: equipo de SCD/BSP necesitará acceso a deudas, boletos e información para hacer pago manual
	- Necesidad de portal para listar deudas y marcar conclusión del proceso
	- Step en orquestador que queda bloqueado pendiente de pago de deudas
- Lapi ya tiene soporte para participantes con roles (incluyendo Garantidor/Cider)
- Pendencia principal: documentos para distinguir boletos de IK externo
- Preocupación sobre múltiples equipos involucrados en la ruptura
### Notas Técnicas Adicionales
- Se leyó thread durante co-working, se había sugerido hacer request solo en BFF sin pasar por el frente
- Claudio sugirió crear acoplamiento en complete step, pero se determinó que no tiene sentido
- Flujo actual será para antiguo proceso, con conversaciones sobre estructuración
- Para usar Contrax se necesitan ciertos campos específicos

## Transcrição

Creo que la presentación del refinamiento no es válida para que todo el mundo quede en la misma página en una agenda. Pero el desarrollo lo quise hacer porque quería ver cómo saldría Cloud en la ejecución del plan que fue propuesto. Luego les paso el resultado.
También usé el co-working para leer la thread, y fue genial, no comenté nada porque ese era el camino. Yo le había sugerido hacer un request solo en el BFF, sin tener que pasar por el frente. Esa cuestión de... ¿cómo era? Acabo de olvidar el nombre del método que tú definiste allí. Pero... Iba a crear un acompañamiento en el complete step, ¿sabes?
No hace sentido. Claudio había sugerido eso, pero yo comenté que este acoplamiento aquí no hace sentido. Deja el frente de requisitar. Y después continuamos. Bueno, terminado. Y chicos, creo que solo un punto, rapidito. Pensé en esto un par de días atrás y creo que materializó.
hasta el efecto, creo que AIA, el desarrollo asistido por AIA, jugó por tierra ese concepto del límite de WIP, de DOOM al menos. Porque podemos paralizar mucho el trabajo, así que no será incomún lo que suceda aquí. Lo que aún necesito estudiar, no sé si alguien ya tiene una respuesta buena para esto en el mercado, es si todavía limitamos en algún otro punto, si reestructuramos el campamento de alguna otra forma.
Tal vez deberíamos limitarlo en CodeReview, no sé cómo organizamos el trabajo. Porque en el desarrollo mismo, creo que va a ser muy común tener este efecto aquí. Yo creo que el punto va a ser más a nivel de historia, desde mi punto de vista, y no de tareas, de hecho. Entonces, un tema específico, podemos...
N tareas. Creo que el IP debería ser a nivel de historia o épico, por ejemplo.
¿Qué es lo que tengo que preguntar en la práctica aquí, Ronaldo?
Puedes programar 2 o 3 cosas para cada desarrollador en términos de desarrollo. Es decir, el web ya fue refinado, las otras estructuras ya fueron refinadas. Tenemos de 2 a 3. Comenzaría con 2, pero subir de 2 a 3 ya es un esfuerzo cognitivo alto para todo el mundo. Necesita disciplina, proceso, internamente, que es algo que es muy personal, algo que yo puedo ver. Mateo, si quieres trabajar, haces de esta forma aquí.
Mateo necesita aprender a lidiar con este escenario. Entonces, el mínimo que creo que es viable aquí sería 2, daría para ir para más, pero a medida que vamos ganando maturidad con el proceso. Bueno, tal vez todavía vale un Limit Weak, pero creo que aquí el escenario ya no es más un para un, como era en el pasado, creo que esa es la evolución que tenemos aquí.
Sólo comentando lo que Orale trajo, creo que el contexto no puede cambiar mucho, creo que tiene que ser más en esta base. ¿Qué está siendo entregado? Son dos actividades, pero ¿para qué? El propósito es el mismo. Es posible hacer el desarrollo en tareas, pero la entrega es la misma, ¿sabes? Se puede llevar a cabo más temas, podemos llevar a cabo más temas de la misma manera.
Una tarea es analizar un aplicativo y después otra en customizar el web. Son dos cosas completamente diferentes de las dos tareas de ver un aplicativo. Los chicos del TechLeads Club, creo que Mati también vio su workshop allí, citaron el agrupamiento de tareas, el tamaño de tareas. Puede ser otro factor para nosotros también.
Porque, como seres humanos, tenemos una tendencia a romper el trabajo en un escopo menor de lo que podríamos hacer con el IA. Él citó un ejemplo. Si no me equivoco, era un día, porque él se acostumbraba a romper la tarea como ser humano, pero con Ailip, él colocaba un trabajo que más o menos le llevaría una semana, porque era más fácil de gerenciar.
una única tarea mayor usando a nosotros. Creo que era algo en esa línea, si no me equivoco, que él nos sugerió.
es compleja, fue allí, hizo todo lo que tenía que hacer, muy bien hecho, pero ahí le entregué un PR para revisar y nadie lo hizo, porque tiene 30 archivos diferentes y es muy complejo de ser... tenemos que tener un problema de gargalo en el Code Reveal, ¿no es así? Sí, yo creo que aquí es donde hace sentido tener un límite, porque si nosotros, no sé, pujamos muchas cosas en la vela, nuestra tendencia con el Code Reveal va explodiendo.
Nuestro nuevo lugar gala es el CodeReview, es allí donde vamos a conseguir limitar y garantizar que tengamos evasión. Pero bueno gente, disfruté bastante aquí, hasta luego. Bueno, creo que eso es todo por hoy, chicos.
¿Puedo poner la foto de él? Sí. Una duda rápida. Voy a compartir la pantalla de aquel cliente que está casi escribiendo. Estaba mirando su histórico y me pareció extraño, chicos. El contrato quedó listo el día 22, pero solo apareció la tendencia para la asignatura el día 25. Hoy la tendencia de asignatura se realiza cuando el cliente accede a la pantalla de contrato.
Entonces, teóricamente, él ha parado desde el día 22, ¿no? No es de ahora. No, él accedió al apelo del contrato el día 25, pero llegó a esta etapa el día 22, eso es. Lo que está sucediendo es que alguna política para llegar a esta etapa aún no se ha concluido.
Él está cayendo en aquel, estamos analizando su propuesta, entre más tarde. Ya hablé con él aquí. ¿Con el cliente? Sí, él va a hablar con el cliente. Dice que ya puede hablar. No, no, está hablando con Bergamín. Bueno, puede entrar en contacto. ¿Pero él sabe cómo consultar las condiciones? ¿Él sabe minimamente trabajar en la OMS? ¿Puede acceder al link?
Yo para entender, necesita de más contexto antes de llegar al cliente. Pronto, está bueno. Bueno, este fue muy rápido. Entonces, vamos a llamar al cliente para obtener el feedback, incluso porque ellos están haciendo esto en la jornada de autoservicio en la cadena actual.
Así que vamos a seguir lo que ellos ya están haciendo, pero también en Esteranova. Entonces, le pedí que nos enviara el feedback y lo compartí con ustedes. El otro tema es sobre el refinamiento de la RUB que tuvimos ayer, esos puntos de preocupación, de riesgo, ¿no?
¿Qué voy a mostrar al cliente y tal? Entonces, hoy tuve un discurso de ser educado. con Vitinho, él es el punto focal, y él dijo que realmente tenemos que tener cuidado en lo que vamos a decir al cliente, no podemos... Entonces, ¿qué combiné con él? Como tendremos las brechas de valor, y la primera está muy enfocada en el estatus, vamos a compartir con él cuál estatus vamos a tener.
en esta primera entrega, y quería tomar los términos correctos con ustedes, que son aprobados. No recuerdo los términos, ¿sí? Así que solo quería tomar estos términos correctos con ustedes, cuidar hasta el protótipo, ¿sí? Pero Raúl no está aquí. Así que solo pasamos de un poco de resumen. Entonces, yo tomo los términos con ustedes y digo, oh, Victim, en esta primera entrega, él verá estas etapas y solo tendrá estos estatus, ¿no? Más macros aquí, ¿bien? Entonces usted dice, bien.
hasta la sexta, al máximo, y nos vuelve aquí para no detener el desarrollo de ustedes. Y en paralelo a eso, yo ya pasé el Figma de toda aquella propuesta que Raúl hizo que tiene las partes del refluxo, y él va a mirar, pantalla a pantalla, lo que estamos colocando de status, de feedback, para decir lo que puede y lo que no puede.
Y en la semana que viene, Raúl regresando de... yo hago una conversación con Vitín para que hagamos de nuevo la propuesta y luego hacemos un nuevo refinamiento con esta nueva propuesta, ¿está bien?
¿Puedo centrarme en ti, Renato? ¿Puedes enviarme, o no sé si está más fácil para alguien aquí, para enviarme cuáles serán los estatus que tendrán en la primera entrega? Yo mando, está bien. Básicamente es el estatus de cliente de la LAP, pero yo mando lo correcto, lo previsto, inicial y final. Bueno, que idea, ya valido con ellos.
Así que eso es, lo conseguimos desbloquear para ya ir tocando. Y el otro tema que comenté con ustedes, sobre ese tema de CCD-MAM, que necesitamos de algunos... para poner en la lápiz algunas informaciones, ¿no es así, Ru? No sé si he podido evolucionar en esto, si necesitamos hacer algo, si no, todavía estoy...
perdida de este tema, para saber si hay que enderezar aquí. Disculpa, ¿cuál? CCB-MAME. ¿Nos vamos a tener que mover la lápida? ¿Cómo es que quedó eso? Va, va. Porque entonces tenemos que crear la historia en Gira y puxar un refinamiento rápidito con el equipo aquí.
¿Podemos organizarnos hoy para llegar mañana, entonces, con el personal? Fechamos en su propuesta, creo que tenía que ver con los débitos, ¿verdad? Sí, los débitos.
Tal vez es solo un error. En realidad Nata le dio un comentario para distinguir lo que es IK interno y externo. Ah, por eso es que yo suelo, no sé. Bueno, no sé si has llegado a ver el comentario de él, pero... No, no, no, no he llegado, lo voy a ver allí. Pero hay una señalización allí, si hay alguna...
¿La interna o la externa? Bueno, y entonces podríamos tocar, no sé, ¿qué crees que podríamos sacar, Aurelio? ¿O lo traemos al equipo?
Bueno, lo que tengo de preocupación es... Vamos a pujar, pero te quedas con Aurelio, ¿cierto? Creo que solo necesitamos confirmar después si hay algo más además de eso, Tati. Solo necesito tomar la lista con Enrique. vamos a liberar los interpuestos, ¿sabes? liberar los interpuestos para almacenar la información solo que... no se si lo dijiste antes porque estaba leyendo algunas cosas aquí pero...
y tenemos que colectar esa información de qué? de la política que comentaste, que retorna los datos de las dígitas del cliente, la multa y otras informaciones. Entonces tenemos eso para alimentar. ¿En qué momento vamos a hacer este proceso? Y tenemos otro punto que ahora es, dadas estas informaciones, ¿cómo calculamos el valor de desembolso del cliente? Ahí está Renato, en Contracts, ¿cómo vamos a calcular el valor de desembolso? Y no solo eso, ¿cómo vamos a operacionalizar? O sea, el equipo de...
de la SCD, de la BSP, va a tener que tener acceso a esta deuda, los boletos, las informaciones, para hacer el pago. El pago es manual, no es automatizado. Entonces, ellos necesitan acceder a un portal o algo que liste las deudas, marque, y tienen la opción de concluir, finalizar este proceso.
Y ahí, mientras eso, dentro del orquestador, tenemos un step que está parado, bloqueado, pendiente de pago de deudas, no sé, no sé, alguna cosa del genio. Mientras esta tarea de back-off no sea concluida, no sé si pensamos en todos estos escenarios, hay muchas cosas, ¿no? Sí, porque...
El flujo que vamos a hacer ahora, ahora, ahora, es para que sea antiguo. Al menos está la conversación de los locos, ¿vale? Tengo que ir ahora a la nueva. No, no, la IKEA está más adelante de lo nuestro aquí. Pero está un poco loco con esas conversaciones de si se sirve o no la estructuración y la estructuración, pero el primer combinado que teníamos, que quedó, era para estar en Chile, ¿sabes?
para poder usar contrax, pero para usar contrax tienes que tener estos campos ok, voy a crear este, ya les voy a dejar para ustedes bueno, gracias. Ah, yo solo voy a ver porque creo que había algunos otros puntos que Natan había levantado en Spike no llegó a pasarte, ¿verdad Tati?
Enrique Fue aquel que te encaminé, no sé si fue aquel que me pasó. Voy a verlo con calma, porque no veo el detalle. Lo que tengo es IKEA y otros débitos que estamos contemplando en esta discusión. Participantes, incluyendo Garantidor, entiendo que a Lapi ya tiene eso. Tiene suporte, va a tener todos los participantes y tiene un perfil, tiene el rol de la persona.
¿Sagrant Doors? ¿Cider? ¿Cómo se llama? Sí, dentro del objeto participante. Sí. Hay un tipo de operación para discriminar diferentes perfiles, entiendo que ya tenemos eso también. Y documentos para boletos de I.Q. externo, al menos eso es lo que me dijo Enrique, lo que yo creo que fue lo que comentó Nathan en la discusión con Aurelio.
que voy a abrir ahora aquí también.
Entonces, la pendencia del lápiz, a principio, sería esta.
Serían documentos, ¿no? Si tiene que mexer en alguna cosa, ¿no? Ni siquiera si ya no tiene soporte a una clasificación de este tipo. Un metadado o alguna cosa. Sí, entiendo que es indiferente, pero tal vez la origen, la BIU va a necesitar colectar esto del cliente, ¿no? De alguna forma. Sí. Pero en la Luapplication tendría una referencia al documento interno y externo.
Creo que eso es indiferente, ¿no? Tal vez no haya ninguno en el interno, ¿no? Sí, pero eso sería el tipo de cartón que haría. Voy a decir que esto está bien rompido. Estas rupturas de varios equipos me preocupan un poco. Yo también. La última reunión que tuve en Inversum me apuntó a un camino que...
No era el primer discurso con el que habíamos hablado, hasta que me dijeron que estaba muy emocionado con esto.
Vamos a marcar el final del día. ¿Qué piensas? Después organizaremos eso y mañana a las 2 tenemos el horario con el equipo. Después vamos a variar ese tema. Fecho, fecho.
¿Tú también te pones? Puedo, puedo. Está bien, entonces nos organizamos.
Fechado, pessoal. Si quieres poner a alguien más importante, puedes ponerlo en la agenda. Para ayudarnos a estructurar la historia, o la iniciativa, no sé.
Obrigada, gente. Fechamos. Tchau, tchau.

---
title: Estrategia de Migración a CCB-MAE y Arquitectura ‣
date: 2026-05-26
datetime_madrid: "2026-05-26 18:21"
datetime_brt: "2026-05-26 13:21"
source: notion-meeting-notes
notion_page_id: 36ced3be185b8027958fff97465326ea
notion_url: "https://app.notion.com/p/36ced3be185b8027958fff97465326ea"
series: Avulsa
type: Alinhamento
language: ES
topics: [Top-up & CCB-Mãe, AutoEquity, Contratos, Nova esteira]
people: [Fabio]
has_summary: true
has_transcript: true
transcript_words: 4202
raw: _raw/reunioes/2026-05-26_estrategia-de-migracion-a-ccb-mae-y-arquitectura/notion-465326ea.md
raw_id: reu-2026-05-26-estrategia-de-migracion-a-ccb-mae-y-arqu
---

# Estrategia de Migración a CCB-MAE y Arquitectura ‣

## Resumo

### Ítems de Acción
- [ ] Equipo: Ampliar el roll-out del perfil oro con cartón de crédito esta semana
- [ ] Equipo: Cambiar parámetro para incluir clientes con y sin cartón de crédito en el roll-out
- [ ] Equipo de Liga: Definir el valor de la tarifa de reevaluación de garantía (si es porcentaje o valor fijo)
- [ ] Fabio: Discutir con abogados el formato de contratos CCB (aditivo vs quitativo)
- [ ] Equipo: Presentar justificativa al Banco Central sobre tarifa de garantía si es consultado
- [ ] Equipo: Evaluar uso de modificación de fecha de vencimiento para acelerar migración de legado
### Segmentación de Clientes y Estrategia de Roll-out
- Se identificaron tres grupos principales de clientes:
	- Clientes con cartón de crédito (roll-out acelerado)
	- Clientes sin cartón de crédito (velocidad más controlada)
	- Legado que debe migrar a CCB-MAE
- Dentro del legado hay dos subgrupos: clientes que pedirán top-up (oportunidad para migración) y clientes que no pedirán o no tienen límite disponible
- Para clientes sin top-up se pueden adoptar estrategias como reestructuración de contrato
- Perfil oro con cartón de crédito ya está habilitado en la estera actual para salir con CCB-MAE
- En arquitectura nueva, independiente de contratar cartón o no, todos nacerán con CCB-MAE
- Decisión: Se cambió el criterio de roll-out para no depender de si el cliente tiene o no cartón de crédito, ya que es solo un parámetro fácilmente modificable
### Convivencia de Arquitecturas Actual y Nueva
- Las arquitecturas actual y nueva convivirán al menos hasta final de año
- Estera actual: Solo nuevas originaciones con CCB-MAE, comenzando con perfil oro
- Hasta 30 de junio (final de Q2), todas las originaciones de auto equity saldrán con CCB-MAE en la estera actual, con o sin cartón de crédito
- Arquitectura nueva: Ya entregado perfil oro, otros perfiles de riesgo se añadirán hasta final de Q4
- A medida que se agregan perfiles en nueva arquitectura, se "deshidrata" la estera actual
- Momento llegará en que solo habrá originaciones en nueva arquitectura
### Top-up y Migración de Legado
- Todo top-up se hará en la nueva arquitectura, independientemente de dónde fue originado el cliente
- Cliente originado en arquitectura antigua puede pedir top-up en arquitectura nueva
- Migración de legado ocurrirá principalmente cuando cliente pida top-up
- Si contrato nunca pide top-up o reestructura, nunca migrará a CCB-MAE y permanecerá con CCB legada
- Habrá un grupo de clientes (corner case) que nunca tendrán CCB-MAE y continuarán sin ella por años
- Migración de legado no sucederá al mismo momento que top-up esté disponible para quienes ya tienen CCB-MAE
### Proceso de Top-up y Estructura de CCB
- Top-up por quitación: Se elimina contrato original, se emite nueva CCB-MAE con una hija única
- Después del primer top-up quitativo, todos los siguientes serán por filhos (aditivos)
- CCB-MAE maneja ambos escenarios: top-up quitativo y por aditivo
- Se puede aditivar la CCB-MAE para extender plazo a cada aditivo de top-up
- Contratos CCB-MAE ya prevén en finalidad del recurso ambos casos: aditivo o quitación de deuda anterior
- Componente de propósitos calculará siempre la oferta más atractiva para el cliente
### Consideraciones de Riesgo y Pricing
- Riesgo identificado: Al abrir para todos (con o sin cartón), aumenta cantidad de clientes con acceso a CCB-MAE
- Solo hay dos leads que pasaron por la cadena hasta ahora, objetivo es probar más esta semana
- Tarifa de reevaluación de garantía aún en estructuración - solución no implementada al 26 de mayo
- Ya se cobra tarifa de todos los First Loans, pero falta definir tarifa para top-up
- Se necesita definir valor de tarifa de evaluación de garantía y justificativa para Banco Central
- Decisión de hacer en estera actual y nueva fue para no asumir riesgo muy grande corriendo para cumplir plazos
### Oportunidades de Mejora
- Expectativa de mejorar conversión de top-up significativamente (potencial 3x)
- Experiencia actual es mala - algunos casos se envían a comercial
- Mejora vendrá de: cambio de jornada + nuevo formato CCB
- 90% de conversión hoy es formato quitativo
- Se podrá reducir bastante el ticket mínimo de top-up (hasta 300 reais), similar a lógica de consignado
- Reducción de costo para cliente: no tendrá costo de registro
- Experiencia será mucho más fácil - prácticamente one-click
- Más del 50% de clientes ya no necesitan actualizar DUT (dejó de ser restricción en varios estados)
- Oportunidad: Usar modificación de fecha de vencimiento para acelerar migración (80,000 contratos del legado no han cambiado fecha)
### Componentes y Equipos
- Equipo de emisión de contratos es componente que actúa en ambas esteras
- Equipo de modernización de arquitectura/Business Platform entrega perfiles de riesgo en nueva arquitectura
- Equipo de estructuración y reestructuración cuidará todo top-up y migración de legado en nueva estera

## Transcrição

evitablemente acelerado, que es quien tiene cartón de crédito, porque el cartón de crédito viene junto con la estructura de CCB-MAY, y tenemos otro público, que es quien no tiene cartón de crédito, que también va a estar dentro de la estructura de CCB-MAY, pero tal vez en una velocidad más controlada.
Después hablaremos un poco... un poco de eso cuando entramos en roll-out. Y también tenemos el legado, que son los clientes que deben emigrar para CCB-MAMI. Dentro del legado tenemos al público que va a pedir top-up. Voy a aprovechar el pedido de Topap y podemos hacer campaña y un montón de cosas para cambiar toda su documentación. Y tengo otro público que no tendrá Topap.
o no pedirá, o no tiene un límite disponible. Y hay otras estrategias que aquí necesitamos profundizar un poco más y podemos adoptar. Una reestructuración de contrato, por ejemplo, podríamos aprovechar para migrar toda esta documentación. Aquí necesitamos dar un clic más amplio.
Y cuando entramos un poco más en estos casos de uso, creo que lo que tiene que quedar claro para todo el mundo es que la arquitectura actual y la nueva van a convivir. Así que, al menos hasta el final del año, me corrijan aquí el equipo si hablo mal, pero al menos hasta el final del año tendremos CCB-MAY en la estructura de la jornada actual y CCB-MAY en la jornada nueva.
¿Y cómo va a funcionar? Tratamos de representar aquí las dos estrellas. En la estrella actual, solo tendremos nuevas origenaciones con CCB-Mãe saliendo de ella. Entonces, solo LIDI nuevo que venga por la estera actual, este LIDI ya va a salir con una CCB-Mãe. ¿Y cómo va a funcionar esta...
esta división de público aquí. Tenemos el perfil oro en la cadena actual, que ya está listo para recibir la estructura de CCB-MAY. por cuenta del producto de cartón de crédito. Aquí es una cuestión de ampliar el roll-out de este público, que es lo que queremos hacer todavía esta semana. Entonces, todo el perfil de oro con cartón de crédito, en la cadena actual, ya está.
habilitado para salir con una CCB-muy. Si no entienden, me interrumpen porque es confuso. todo auto equity con cartón de crédito, te da CCB. Y si el auto equity no tiene cartón de crédito, no puede tener CCB. Hoy no, pero va a poder en la esfera actual.
Creo que es más una estrategia de roll-out. Creo que todavía tenemos que tener algunos casos reales pasando para evaluar el impacto. Después de que esto suceda, que estamos haciendo con el perfil oro, vamos expandiendo para el perfil no oro. Y también hay la cuestión de las alteraciones de encuentros que estamos haciendo para conseguir abrazar estos otros perfiles adentro.
Porque tiene la complejidad y la formalización que sea. Lo que no entendí es si el cliente decide tener el cartón de crédito o si el cliente decide no tener el cartón de crédito porque hizo muda a CCB.
Es posible, sí. En la arquitectura nueva, inclusive, ya habilitamos el cartón de crédito para el perfil de oro, y independiente de si contratamos el cartón o no, nacerá con CCBMAY. Es que en un primer momento vamos a colocar solo a los clientes que están saliendo con cartón para validar, después podemos retirar esta clave y todos los clientes salen con su celular.
No, no, más es que estoy intentando entender un motivo y no estoy conseguiendo entenderlo. Se puede como falar con todos los clientes que comienzan por la letra A, ¿qué voy a hacer? Y los que comienzan por la letra B, no. Podría ser otro criterio. ¿Hay algún motivo por el cual estoy haciendo eso, con ese criterio?
de tener o no tener un cartón, o de algún otro. No, yo creo que es por la simplicidad de nuestro lado de hacer el control de la escuela. Creo que es un riesgo, Sergio. Creo que es un riesgo porque a partir del momento en que abramos para todo el mundo con o sin cartón, aumenta la cantidad de clientes que tendrán acceso a CCB MAM.
Esto es un riesgo, porque hoy solo tenemos dos líderes que pasaron por la cadena, así que creo que el objetivo aquí, principalmente esta semana, es probar más lo que se hizo. Y el segundo punto es tarifa. Hoy vamos a cobrar a TC de todos los First Loans, pero a partir del momento en que este cliente solicita un top up, todavía estamos estructurando esa tarifa de reavaliación de garantía.
Así que cuanto más clientes tengamos dentro de la estructura de CCB Más, si ellos piden top-up, hoy, el 26 de mayo, Aún no tenemos la solución de la tarifa de reavaliación de garantía implementada. Está en estudio para acompañar todo este roll-out aquí.
Yo entiendo que queramos caer en la mitad. Por ejemplo, la mitad, imagínate. La mitad de los clientes no quieren un cartón, la mitad de los clientes lo quieren. Me parece mucho más eficiente hacer clientes que comiencen el CPF por 1, 2, 3, 4, 5, versus que comiencen por 6, 7, 8, 9.
Porque estoy queriendo testar también si un cliente no quiere cartón de crédito, si se ve más y también funciona. Entonces, si ustedes quieren restringir el tamaño, se llama 80-20. pasa un algoritmo que sea 80% de una cosa y 20% de la otra. Pero no estoy viendo el valor de hacer para un cliente que no te prefiere, que no.
porque tengo cartón de crédito. Fabio, habla también por ahí. Estoy intentando entender la lógica de las decisiones, no más que tengo una opinión muy fuerte sobre qué tiene que hacer con o sin cartón.
No estaba con eso en la cabeza, porque los tiempos son tan cortos aquí, de un para el otro, que no estaba preocupado con eso, honestamente. Me estaba diciendo, es esta semana que va a hacer el rollout, entonces, putz, yo no estoy en el... ¿Me corrige si hablo basura? Esto es un parámetro. Nada impide que cambiemos ese parámetro, Serge. Entonces abrimos con cartón y sin cartón.
¡Eso es fácil! ¡Va para arriba! ¡Bien! solo tendremos nuevas solicitaciones de empresas saliendo con CCB Money. Y esas nuevas solicitaciones son perfil oro, perfil no oro, con o sin cartón. Ahí, en la nueva arquitectura, ¿qué es lo que vamos a hacer? También vamos a tener nuevas solicitaciones de empréstimo.
de la misma manera que en la arquitectura actual. Sólo que aquí va a ser en una velocidad un poco menor que en la arquitectura actual. ¿Por qué? Porque la nueva arquitectura todavía está siendo construida. Entonces, entregamos el perfil oro, vamos a pegar ahora otros perfiles de riesgo.
Entonces, a medida que el equipo de modernización de arquitectura Terminando la arquitectura nueva, nuevos perfiles serán considerados y vamos a parar de originar aquí y esta gente va a empezar a venir para acá. Entonces es como si fuéramos, poco a poco, deshidratando esta esfera.
y colocando las nuevas originaciones aquí en la nueva arquitectura. Entonces, llegará un momento en el que no tendremos nada de nuevo de allí, siendo originado por la arquitectura actual. Y en paralelo a todo esto, tenemos el top-up para clientes que ya fueron originados en la estructura de CCB-MAM.
No estoy hablando del legado, estoy hablando de aquel cliente que ya tiene una CCB-MAM y quiere pedir un top-up. Esto aquí estará disponible para todos los perfiles de riesgo, solo en la arquitectura nueva. Entonces, independientemente de si el cliente fue originado en la cadena actual o en la nueva cadena, siempre va a pedir un top-up por la nueva arquitectura.
Entonces, ¿qué va a pasar? Vamos a tener a todos los clientes nuevos empréstimos con CCB MAM y ellos van migrando de la arquitectura actual a la nueva, a medida que vamos evolucionando con la entrega de la arquitectura nueva, y todo el top-up de estos clientes que ya tienen CCB MAM van a ser pedidos dentro de la nueva arquitectura.
¿Ficó claro? Independientemente de si está en la arquitectura nueva como First Law o no. Puede nacer en la arquitectura antigua y pedir el top-up y ir a la arquitectura nueva. Exactamente. Sí, el punto es que si viene de una CCB madre hasta el final del Q2, ya entra en la nueva esfera como Topap en la nueva esfera. Sí, pero eso que acaba de decir Topap es el caso de la caja de derecha a derecha, ¿no? Leads del legado.
O estos son leads, aquí hay la palabra, ¿no? ¿Leads o contratos? Son contratos legados, ahí. Entonces, si yo negocio aquí, troqué una palabra, ¿tá? Un lead y otra cosa, ¿tá? ¿Contratos d'arquitectura legada? que deben migrar para CCBMAI, cuando ellos migran, cuando tenga TOPAP, ¿cierto? Es el único momento donde la gente va a hacer la migración.
Si un contrato nunca pede top-up o nunca reestructura, él nunca va a ir a CCB. siempre va a estar con la CCB legada. Es así, ¿no? Es así. Si quisiéramos, podemos incentivarlo, pero no sé si vale la pena. ¿Va a tener algún costo de organización? Si vos incentivas, vas a tener que reestructurar el contrato, a pesar de que ya simplemente está el contrato en si o está el contrato no. Vas a tener que trocar el contrato.
Probablemente no hace sentido, no tiene valor y estar haciendo eso no me parece que sea un uso bueno de nuestro tiempo, probablemente. A no ser que eso incentive top-ups en el futuro, podemos hacer una avaliación. Si, no sé, reducir el costo de top-ups en el futuro vale la pena, podemos decidir invertir en eso.
Me parece que es más el punto que tiene que tener el Corner Case de clientes, porque no es un Corner Case sino me parece que va a ser relativamente grande, va a ser clientes que nunca van a tener CCB My, y que de aquí a cuatro años... continuarán sin ter SSBMAI. Por tanto, de alguna forma, tenemos que tener SSBMAI dentro de nuestra arquitectura. Perfecto.
Entrando un poco más en detalle, solo para que quede muy claro, porque este tema envuelve tela actual, tela nueva y uso de componentes, así que solo para dejar a todos aquí en la misma parte. ¿Qué vamos a construir en la pared actual? Siempre hablando de CCB-MAY. El perfil es oro y todos los perfiles no son oro.
renda, vistoría, residencia, garantía de dólares, todo esto estará listo hasta el final del Q2. Entonces, hasta el final del Q2, las originaciones de alta equidad todavía serán realizadas. en la escena actual, y todos van a salir con una CCB-MAM, con o sin cartón de crédito. Hasta el 30 de junio.
Hasta el 30 de julio, exactamente. En la nueva cadena, el equipo de modernización de arquitectura de Business Platform que está tocando la entrega de autos, ya trabajaron en el perfil oro. Esto aquí ya fue entregado, ya podríamos incluir, ya estamos testando, ya podríamos ampliar el roll-out de este perfil de oro, ellos ya van a salir también con una CCB-muy, y aquí, hasta el final del Q4, Itachi, me corrige si digo una mierda, los otros perfiles de riesgos van a ser incluidos dentro de la nueva cadena.
Así que es lo que hablamos. A medida que vamos colocando otros perfiles de riesgo aquí, voy drenando la originación de aquí y pasando para acá. Va a llegar un momento en que no tendré más esto aquí, tendré sólo... Y en paralelo a todo esto, yo tengo un equipo, que es un equipo de estructuración y reestructuración, que va a cuidar de todo lo que es TOPAP.
y toda la migración del legado en la nueva pared. Entonces, todo el top-up y toda la migración del legado se hará ya dentro de la nueva pared y todo el mundo se quedará. con la estructura de CCB-MAY. Así que va a llegar un momento, y esperamos que sea hasta el final del año, que solo tendremos estas dos líneas aquí.
operantes. Esto aquí, a gente va deshidratando la estera actual. Y el equipo de contratos. que es quien va a hacer la emisión de estos contratos, es nuestro componente de emisión de contratos. Él actúa aquí en todas las escaleras, porque lo que él hace sirve tanto para la escalera actual como para la escalera nueva.
Es un equipo que es un componente. Estas dos estrellas se acoplarán a él y emitiremos el CCB-MAM por la estrella actual y la estrella nueva. ¿Al final no?
Yo creo que sí. Si fueras una asesora mía, Gabi, ¿hay alguna cosa que me necesitaría preocupar o alguna cosa que me recomendarías yo hablar? Creo que el único punto aquí, Sergio, es en rela... ¡Opa! ¡Opa!
Eso es genial. Él se ha atrapado. Listo, ahora sí. Creo que... Ah, él se está atrapando. Déjame sacarlo de aquí. Creo que el único punto es la migración del legado. Por más que la migración del legado sea un top-up, es diferente el caso de uso de un cliente que ya tiene una CCB-muy,
y va a pedir un top-up. Cuando hablo de legado, no tiene una CCB madre, así que va a entrar dentro de la nueva jornada. va a pedir un TOPAP y vamos a tener que migrar todos sus contratos. Entonces, la migración del legado, muy probablemente no va a suceder en el mismo momento que el TOPAP esté disponible para quienes ya tienen CCB-MAY.
Bueno, déjame entender aquí el proceso, y ya paso para Tati o Fabián, o todo el mundo aquí. Déjame hacer una pregunta, a ver si consigo hacer una pregunta que sea más o menos inteligente. Yo soy un cliente que... tengo una CCB anchiga, normal. Por tanto, no ligado, normal y demás. Ahí el cliente quiere un topac.
Un saludo y hasta la próxima. Acontece en dos momentos diferentes. Acontece en dos fases. Una, yo hago una quitación. del contrato original. Igual que hoy hago un TOPAP por quitación, no por aditivo. Hago un TOPAP por quitación. Entonces, ¿qué va a pasar en un TOPAP por quitación?
usted quita, emite una nueva CCB-MAI, desembolsa internamente el saldo remanescente. y libera un valor adicional en la fila del CCB. ¿Es así que sucede o no? Porque cuando ahora usted habló, quedé con la duda de si realmente es así que lo estamos haciendo de otro modo.
Es así que va a suceder, exactamente eso, él va a ser un papá piquetativo. Yo voy a matar el contrato que él tiene aquí y él ya va a nacer con una madre CCB y una hija. solta, una hija única, entonces ya va a entrar dentro de la estructura de CCB-MAY, eso es todo.
y que tiene que hacer un último topape quitativo. A partir de ese momento, nunca más hará topapes quitativos porque siempre va a estar haciendo topapes por filhos. Siempre van a ser filios, de estos papis por filios, no tiene que caerse el contrato, sino que es equivalente a colocar un aditivo, o si es duvidoso. Yo creo que depende.
Yo creo que la madre CCB no, pero lo que sé es que las condiciones que ofrecemos a los clientes, muchas veces, en el formato que está activo, para el cliente es mejor. porque podemos dar más tiempo, las condiciones de este top-up son mejores. Entonces, tengo una duda. Tengo una duda si se muere.
o si lo resignificamos, porque al final recibirá a su madre, sí, siempre estará ahí. Pero tal vez en algún momento, en vez de solo añadir un aditivo... Puedo tener a Filhote, que era el fortalecero del cliente, o algunos aditivos que vamos a juntar, quitarles y generar una nueva CCB.
Si eso fuera así, sería como pegar una CCB-Mai a 10 años y ahí haces la primera fila que a 5 años, la segunda que pasó a 2 años. será 5 de nuevo y por tanto aumento de inicial, no sé, imagino que alguien debe ter pensado en esto ya en un lado de negocio. Eso está resolvido, ¿no? Porque si no, si a gente está restringida... Resolvido no, pero estamos pensando en eso.
La CCB-MAY lida con ambos escenarios, Sergio. Tanto TOPAP equitativo como TOPAP por aditivo.
La diferencia es que hoy en día tenemos que realienar y etcétera, ¿no? En el camino no hay. ¿Qué? ¿Caminar para...? No entiendo.
Sí, bueno, Fabio, usted dijo que eso lo percibieron ahora, entonces estoy tratando de entender, en ese tiempo de ahora hasta ahora, ¿qué es lo que ustedes resolvieron? No, no lo resolvimos todavía, porque siempre que pensamos en algo de negocio, después tenemos que volver con los abogados, ¿no?
Porque lo que me gustaría hacer es lo que usted dijo, hacer una CCB madre con 10 años, y voy haciendo fillote y voy a empujar este problema para daquí a 5, solo que daquí a 5 tendría que hacer, pero tal vez no necesito ni hacer eso. lo que Camila dice es que consigo hacer en el back, a cada aditivo de top up, también puedo aditivar a CCB-muy para esticar el plazo de ella, entonces tal vez eso sea un...
No es un problema, y lo que queremos hacer en el componente de propósitos, voy a querer calcular siempre la oferta más atractiva posible para el cliente, o sea, sólo poniendo un aditivo. Si él me pidió mil reales, no necesito hacer camballota, cabe, pero si él me pidió 20.000.
Probablemente tengo que mover la fila 1 y no hacer una fila 2, solo una fila 1B, que es mejor. Eso tenemos que pensar cómo hacerlo, ¿sí? Xena está... Pero bueno, eso no es un problema. ni sistémicamente, y ya hemos hablado con Camila sobre eso. Sí, se está resolviendo el BAC. Sí, ya está resolvido. Incluso, nuestros contratos de CCB-mujer, en la finalidad del recurso, ya prevén
o va a ser un aditivo o va a quitar una dívida anterior y va a dar un saldo para el cliente. Eso ya está hasta dentro de la minuta. No quiere decir que siempre necesite empilar aditivos, puedo siempre empilar las otras cosas que están ahí. Entonces, este detalle que aún no hemos profundizado, pero...
Yo, por lo menos, estoy cómodo y lo que puedo resolver sin mucha dolor con este formato que fue creado. Entonces, rápidamente, antes de que te digas, ya que estoy con el micrófono abierto, tú preguntaste, Sergio, a Gaby si tiene que preocuparse por alguna cosa.
En mi cabeza, en términos de... proceso y roll-out no, las dudas son más esas de negocio. Entonces, esa que estábamos hablando de cuál es el formato de las CCBs, fillones, necesitamos discutir y aprender haciéndolo. Otra cuestión de la tarifa que Gaby ya trajo, la tarifa de evaluación de garantía, inclusive pregunté a Flavio, ya la tenemos registrada por causa de Autofin.
Pero su valor es más bajo, necesitamos definir cuánto queremos cobrar. El equipo de Liga fue cuando descubrió si podemos hacer un porcentaje o tiene que ser un valor fixo. tipo de justificativa que tenemos que presentar al Banco Central en caso de que consulte. Entonces son estas pequeñas cosas que vamos haciendo, y también si en el comienzo tengo...
200 contratos y no pude cobrar mil reais de taxa de garantía en autopapo y cobrar 500, ok, ¿no? Es parte del costo de aprendizaje aquí de... Entonces los puntos de preocupación son más esos de negocio que vamos aprendiendo y cada vez que tenemos una discusión cobramos un negocio nuevo.
Lo que yo iba a traer era esta misma duda de Sergio, no sé si quedó claro para todo el mundo, porque podríamos hacer todo en la esfera nueva, pero estaríamos asumiendo un riesgo muy grande aquí de hacer todo corriendo para cumplir plazos aquí. que tenemos alineados con cartones, en fin, es muy arriesgado. Por eso decidimos hacer en la esfera actual y en la esfera nueva. En el caso de Topak, que vamos a hacer en la esfera nueva,
Estamos tomando un riesgo aquí de tener a todo el mundo en la nueva esfera, pero estamos cómodos con ese riesgo. Creo que era sólo importante dejar bien claro para todo el mundo ese punto.
Incluso otra cosa que vimos el año pasado, una oportunidad que vamos a tener para intentar migrar más rápido, es usar la modificación de la fecha de vencimiento, que es un motivo volumoso de reestructuración, que en realidad no tiene nada que ver con negociación, no tiene nada que ver con atraso, pero usamos esta disculpa, y también ya lo incorporamos a la originación, estamos viendo cómo hacer eso, para que el cliente pueda escoger la data de vencimiento en el momento de la originación, pero tenemos un legado de 100.000 contratos, 20.000 ya cambiaron la data, 80.000 no lo hicieron,
podemos usar esta oportunidad para acelerar un poco la migración de formato de contrato. Y eso estimulará un poco más. Está claro. Está entendido, ¿no?
¿Cuál es la expectativa de mejora de conversión de Topapi que tenemos por causa de esto?
¡LUCAS!
No, no lo hicimos, tendremos que empezar a probar aquí. Podría hacer cualquier ejercicio aquí, pero no sabemos cuál será la reacción del cliente. La conversación era algo parecida, un poco por encima en adjetivos, pero el porcentaje es muy pequeño. Ellos no optaron por seguir el adjetivo justamente por esa restricción de plazo que normalmente tenían. Así que no es tan grande, pero aquí hay una diferencia adicional, aquí hay una reducción de costo para él.
Debe haber alguna diferencia en la cuestión. El no va a tener que registrar, no va a tener custo de registro. Entonces, en tesis la oferta es un poco mejor. La experiencia va a ser mucho más fácil, porque va a ser aquel negocio de... Él solo va a clicar y en tesis ya va a tener la cuenta. Y él en tesis no tiene esa...
Hoy, creo que la pregunta sería, desde hacer un clic a un tipo que esté interesado en Topap hasta que haya desembolsado, ¿cuál es la conversión?
Sí, en la aplicación hay más dinero. Para que cliques en hacer más dinero, eso genera un lead. Depende de cuál es el momento que genera el lead, es el 30%. El End-to-End de Topap ya está filtrado por el PA, ya tiene un... Pero es que quien aparece para hacer el click es el PA, entonces es más o menos eso, unos 30-35% de... El potencial es 3x
Sí, porque hoy la experiencia es muy mala, así que no sé si podremos atribuir al formato de CCBMain o la mejoría que vamos a hacer en la experiencia con la nueva arquitectura que va a ser finalmente OneClick. Sí, porque yo he visto las dos cosas hoy, él, esa experiencia… Es que el One Click sin CCVMy no existe. CCVMy es uno de los componentes…
es de un clic. Si tengo que hacer una quitación de un contrato, no es de un clic. Podría ser, porque ahora en algunos estados no necesita más actualizar el DUT, esa era la fricción. del IKEA, ¿no? Necesitaba actualizar el DUT, ¿se acuerdan de eso? Entonces, para realizar la actualización de un contrato, necesitaba actualizar el DUT, y después de eso, esa era la gran restricción, por eso no podía ser un clic. Ahora, más del 50% de los clientes no necesitan realizar la actualización del DUT, porque eso no se convirtió más en una restricción de los estados.
Así que sí, ya daría. Nuestra experiencia en la arquitectura actual no es buena. En algunos casos, nos mandamos a él para hablar con él en el comercial. Principalmente porque él dice que no valida los datos bancarios. Es muy específico de la jornada. Cuando él dice que no valida los datos bancarios, eso va al comercial y se convierte en un click.
Así que tendremos estas dos cosas, ¿no es así, Fabio? Tendremos un cambio de jornada y un nuevo arranque. Lucas, tengo una pregunta. Hoy, de todo lo que se convierte en Topapé... 90% es en el formato que está activo, ¿cierto? Sí, sí.
Por supuesto, principalmente por el ticket, que se puede hacer en el plazo del compromiso de renda, etc. Y esta regla no es influenciada por la CCB-MAY, ¿no es así? como o sin recibir la madre, continuamos teniendo esta cuestión de si tomo la dívida antigua, la reestructuro y a largo plazo todavía puedo dar más dinero a aquel cliente.
Muchas gracias.
Buena. ¿Alguna cosa más, Nalu? Ah, hay otra cosa aquí, rapidito Nalu, solo para no perder el gancho aquí, que yo creo que va a aumentar la conversión también. Vamos a poder reducir bastante el ticket mínimo del top-up. ¿Puedes formar tu voz? Ah, pues va. Entonces, ¡fálane!
Leite, cerveza y leite, pensamiento, ¿entiendes? Entonces, vamos a hacer un top-up de 300 reais, vamos a poder hacerlo, ¿no? Va a ser la misma lógica que teníamos del consignado antes, que teníamos... una recurrencia mayor. Vamos a ver cómo va a funcionar esto.
Boa, fixón. Ala, cinco minutos de volta para todosvoses. Abrazo.

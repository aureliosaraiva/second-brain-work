Here is the result of "fetch" for the Page with URL https://app.notion.com/p/36bed3be185b8057a475dec11b2a5c2a as of 2026-05-25T19:23:18.153Z:
<page url="https://app.notion.com/p/36bed3be185b8057a475dec11b2a5c2a">
<ancestor-path>
<parent-page url="https://app.notion.com/p/36bed3be185b80318ef5c9c70d70e3f7" title="Reunión de Arquitectura: Top Up y Reestructuración — 25/05/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Reunión de Arquitectura: Top Up y Reestructuración** <mention-date start=\"2026-05-25\"/>"}
</properties>
<content>
<empty-block/>
	### Acción Items
	- [ ] Marcelo a presentar el Figma nuevamente para comenzar de forma visual [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8071ae91de2b3e467fa1]
	- [ ] Aurelio a coordinar conversación con Carol para garantizar alineamiento del equipo de diseño [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8095a499c1f8684c55dd] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8090bdebc028fcec075f]
	- [ ] Renato a revisar la documentación de arquitectura nuevamente [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8052b448e9303c347a53]
	- [ ] Equipo de diseño (Carol, Gabi) a alinear sobre consistencia de componentes entre productos [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8095a499c1f8684c55dd]
	### Flujo de Pre-aprobación y Top Up
	- El flujo de top up incluye una etapa de pre-aprobación con campaña de marca y notificaciones al cliente [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b805288a2d28189354269]
	- El card solo se presenta después de validar en RDA si el cliente tiene pre-aprobación y el valor disponible [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b805288a2d28189354269]
	- El flujo entra directamente en la arquitectura nueva cuando el cliente hace clic en simular [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b800891eecde826b88e2c]
	### Creación de LAP y Arquitectura
	- Se debe crear una LAP con la máxima información posible cuando la persona clica en simular [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80809c99c46f52c14159]
	- El flujo de Jordi se ejecuta en paralelo, creando un acquisition ID y LAP [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8004b648dbc081cfc0e3]
	- El proceso puede descargarse completamente a través de Backend, permitiendo iniciar el flujo desde un chatbot sin necesidad de BFF [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80bc9c38de295f07f7da] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80cf8085f0e45d5d4849]
	- AutoAct tiene endpoint para comenzar flujo por Acquisition ID, y se creará uno nuevo para comenzar por contrato activo [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8075b0e2d306b626fca2] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80d797f9f9da03393754]
	### Componentes y Widgets
	- Se decidió crear un componente de reestructuración y uno de first loan, no múltiples variaciones por tipo de operación [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80779015f0f572f7f242] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80138073ea42801f8216] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8034871ced32489347b6]
	- El orquestador de políticas determinará el tipo de reestructuración según débitos y compromiso de renta [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80138073ea42801f8216]
	- Los widgets deben ser parametrizables, no con múltiples IFs para cada producto [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80cb8c02fe16383030d2] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b801ea7b7d9e501c60f60]
	- El mismo widget se usará para auto y home con variaciones internas de parametrización [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80e18f9fe1e7381f6183]
	### Estructura de Aplicación
	- Customer Journey Web será una sola aplicación con jornada de auto y jornada de home [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80e18f9fe1e7381f6183]
	- No habrá aplicaciones aisladas por operación - mismo deployment para top up, alteración de datos, etc. [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8026ab56e96ffb1f1fd7] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8020850be0170cb5578a]
	- Se pueden tener packages separados (ej: barra primera oferta, barra reestructuración, barra top up) pero el codebase es el mismo [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80579fd6ec9de6595d96] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8026ab56e96ffb1f1fd7]
	- El control de flujo está actualmente con Product Type filtrando steps de LAP por Auto Equity [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b801b8ca3f5217c475571]
	### Orquestación y Pasos
	- El orquestador decide los pasos macro (ej: biometría, mutuoscopia), no las telas individuales [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80a99a8aeded68b1724d] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b804bb4b2ff1af4e515b1] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80a881fae256af45ca6e]
	- Dentro de cada step macro (como "oferta"), el widget maneja múltiples etapas internamente [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80df9d07fa9e865e1ea2]
	- El BFF principal no necesariamente gestiona cada pantalla dentro de un componente [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b806fa11eef8c733834e8] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80579fd6ec9de6595d96]
	### Tipos de Producto vs Operaciones
	- Product Type sigue siendo el mismo (auto equity) [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80a1abb1f3d26c4ad6be]
	- Hay un contexto con operaciones: first loan y reestructuración [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80bfa05ce438e7b5aab2]
	- Dentro de reestructuración puede haber financiamiento, aditivos, negociación [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80bfa05ce438e7b5aab2]
	- Cualquier alteración en el contrato de la persona es una reestructuración [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80ba9c74e1689e6040b1]
	- First loan puede cambiar a reestructuración en el futuro para normalizar nombres [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80ba9c74e1689e6040b1]
	### Preocupaciones de Diseño
	- Existen diferencias significativas en las pantallas entre productos que deberían encajar en un patrón visual de la nueva arquitectura [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80a3a870c99927a1e3f0] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80bfbe03dab6ad229e4f]
	- La experiencia actual de AutoEquity fue reutilizada sin rediseño, usando componentes existentes [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b803d839df1077e39c455]
	- Se expresó preocupación sobre falta de alineamiento entre miembros del equipo de diseño, con cada uno siguiendo direcciones diferentes [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8095a499c1f8684c55dd]
	- El direccionamiento es tener un componente por operación general, no por producto [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b8090bdebc028fcec075f]
	### Flujo de Entrada
	- El front-end tiene su BFF que hace las llamadas, no llama directamente a otros servicios [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80e8921ae80f0a38e5bc] [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80db8d44e774d0f73ce4]
	- La entrada será a través del BFF, manteniendo agnóstico el sistema a diferentes puntos de entrada [^https://www.notion.so/36bed3be185b80318ef5c9c70d70e3f7#36bed3be185b80e8921ae80f0a38e5bc]
<empty-block/>
	<empty-block/>
<empty-block/>
	¿Bien? Bien. Me alegro que me avisaste. Estaba para lanzar DR aquí. Imagino, ya. Me dije para Aurelio. Marcelo ya separó los equipos. Ya, ya. Es más simple de lo que parece. Bueno, vamos allá. Marcelo, creo que cambió bastante el escopo con el que habíamos conversado, ¿sí?
	Sería ideal si pudiéramos presentar el Figma de nuevo para comenzar de forma visual, no sé si hace sentido, Aurelio, también entender por el Figma. Muy rápido, y yo ya estoy anotando algunas consideraciones que voy a preguntar a lo largo de la reunión.
	Un saludo.
	Si, entonces si... Caraca, ¿cuánto? ¡Nuestra madre del cielo! No es peor de la noche. Fue mal, ¿verdad? Me olvido de ese detalle. ¿Sabes por qué puedo estar de mal humor a veces? Sí, tú eres burro, no pensaste en eso antes.
	Bueno, la idea es que en el top up hay un flujo de pre-aprobación, va a venir una campaña de marca y va a caer alguna notificación por cliente. Creo que es el primer punto. Y entrando en el app, este card aquí solo va a ser presentado después de que validemos en RDA si aquel cliente tiene una pre-aprobación para él y cuál es el valor que fue disponible en aquella pre-aprobación.
	Este es el flujo con el que yo estaba trabajando con Alcor. Cuando clica aquí encima, viene a este escenario porque ya presenta la oferta. Y aquí ya entra directamente en el flujo de la arquitectura nueva.
	que va a construir una idea, en ese momento, para que nos alineemos, no existe una lápiz. A partir del momento en que la persona clicó en simular, Yo debería ya crear una lápiz en la tela siguiente, o sea, yo ya debería pegar los datos de la persona y crear la lápiz con el máximo de información posible para llegar a esta tela y seguir en el flujo. Está más o menos aquí, está a la hora de usar este flujo más o menos.
	Se puede entender que él va a pasar, por ejemplo, adentro de la campaña del contrato aditivo para toda la estructura de Jordi y estos flujos se van a dar en paralelo. Aquí se hace un pulo. para vestir una lápida tibia. Y este fluxo aquí, que está en el flec luz, él es responsable por crear un acquisition ID y crear lápida.
	pasando este requisito allí para el África.
	Yo no dependo de entrar en el flujo de reestructuración, por ejemplo, entrar en Customer Journey Web, o en el APP. Yo puedo descargar todo el proceso a través de Backend. ¿Es eso? ¿Por qué te pregunto eso? porque puedo iniciar el Flux a través de un chatbot.
	O sea, en este caso yo no voy a tener un BFF aquí en la jugada. Perfecto. Pero va a tener un endpoint en Autoact... no, no tiene... Tiene un endpoint en Autoact 11, ¿no es así, Marcelo? Ah, aquí tiene esto, ¿no? Ah, no, si tiene esto ahí, todo bien. Solo para revisar que no está orquestrando la creación de la API, ¿no?
	Es como, toma Persson, toma Asset, toma los datos, y yo voy a llamar a Lapi, porque hasta ahorita podría ir. Debería estar orquestando varias IPAs, ¿no? Entonces yo voy a llamar a Lapi. El punto aquí es que, por ejemplo, este chico aquí ya tiene un endpoint para First Slower que recibe un Acquisition ID. Uno de los endpoints es comenzar el flujo por el Acquisition ID.
	Y crearíamos un nuevo, que es comenzar el flujo por el contrato activo. Por el contrato activo podemos tener las informaciones de Persson, de Asset, etc.
	Para ver si está bien también, ¿verdad? Bien, ahí va a entrar el fluxo. El padrón, ¿verdad? Este fluxo que ya está aquí en la tabla de... Ese es el punto de ahí, Renato. ¿Qué es el punto de ahí, gente? Va a estar por la carga de Marcelinho.
	Yo creo que es muy complejo. B4 tiene dos componentes. Uno para First Law y otro para Festituración. Pero lo que yo no haría es crear una variación TOPAP, una variación para alteración de vecimiento, una variación para TOPAP con aditivo, una variación TOPAP sin aditivo, una variación, ¿sabes?
	No, la idea sería... La idea sería este flujo mismo de tipo reestructuración y forzoloro. Porque quien va a, inclusive, orquestar cuál es el tipo de reestructuración, va a ser la política que va a informar. Porque va a depender de si tiene débitos, si está comprometiendo la renda o no, para ir con el flujo correcto.
	Pero la idea es crear un sonido de reestructuración y un sonido de forzador.
	Yo pensé que podía ser claro, lo que me llevó a la idea de separar es por cuenta de estas diferencias de telas. Aquí, por ejemplo, hay un comparativo del contrato anterior con el nuevo. Es algo muy específico. ¿No fue una falla del diseño de no haber aprovechado el mismo...
	¿Modelo? ¿Quién que fue? Porque en teoría, yo creo que... Lo que está provocando Orégano aquí. Está bien que haya diferencias, pero está muy diferente, no sé si... Debería encajarse en un padrón visual que acredita la nueva arquitectura, desde mi punto de vista.
	Y ha cambiado bastante, tal vez no está apareciendo ni lo que está reconfigurando la imagen, está bien diferente. de la originación actual. Lo que hicimos como experiencia también, Renato, fue traer la experiencia que ya era actual. En AutoEquity, esa tela de oferta es la misma tela, no tuvimos ningún proceso de rediseño encima de ella para el nuevo flujo de First Loma. Solo fuimos pegando los componentes ya prontos y creando los widgets.
	Pero concuerdo, porque la tenemos, el valor mínimo la tenemos en Wydgast, ¿cierto? Hay una pierna para eso, ¿verdad? Pero bueno, creo que lo que Aurelio trajo fue... Pero creo que es una decisión arquitectural, porque en mi visión, viendo... Este flujo aquí, pensando que da flexibilidad para el equipo de diseño, elaborar paredes y flujos, vamos a tener esta variación.
	Por ejemplo, si vamos a la política, la política va a decir cuál es el oro o qué vamos a hacer. que se va a crear, si va a ser de reestructuración, si va a ser de aditivo, ¿no? En este punto aquí puede ser que hasta reutilice las mismas paredes. Pero puede ser que tengas experiencias diferentes. Por ejemplo, al final tendrás un debito, tendrás que dar una mensaje diferente al cliente, diciendo que tendrás que quitar tu debito, que tu IQ es este, que tu debito es ese.
	Y cuando llegue a Home, creo que en Home tendremos, probablemente, otras pantallas, ¿no?
	Definitivamente, así como restricoración ya va a funcionar para todos los productos, o sea, no va a haber variación de auto-act y home-act.
	Si tuviera alguna variación interna, estoy hablando de variación textual, algún ajuste pequeño, cambiar un ícone, cosas así. Pero esto pluralmente debería ser la misma tela, excepto si estoy trabajando en una estructura de test A B. Test A B que el equipo está queriendo testar.
	Entonces, internamente en el componente, yo creé dos formas de ver la tela de precificación, de simulación. Pero eso es proporcional, porque estoy haciendo un test de utilización de experiencia, pero no porque estoy haciendo una variación de producto. Entonces eso es algo que tiene que ser leído en consideración, el producto tiene que ser el mismo.
	Pero ese alineamiento con el equipo de diseño es un desconocimiento mío, 100%, porque veo que a veces cada uno va por un lado. Cada uno va con su arte, su capacidad de pensar, y va totalmente diferente, divergente. Estoy muy alerta para Carol, para Gabi, ahí está, en ese sentido. Ahora, está faltando una línea mídica.
	aquí. Podemos pujar después un papo. Puedo pujar un papo con la Carola, sólo para garantizar que está todo el mundo en la misma página, ¿ok? Pero el direccionamiento es que tenemos un componente por general, ¿ok? No por producto. ¿Entendí? Porque ahí muda un poquito, porque ahí no tenemos de... digamos, no tenemos auto-acto, vamos a tener oferta, ¿no?
	Vamos a tener reestructuración, oferta de reestructuración, por ejemplo. Y ahí está, la oferta puede ser de autoact o de home act. Entonces, puedo tener variaciones dentro del producto porque tengo que poner alguna información adicional, por ejemplo, antes estaba diciendo que ahora tengo un costo de IPFA, ahora estoy diciendo que tengo un costo de matrícula de cartón.
	Entonces hay pequeñas variaciones, pero en sí es solamente en ese punto, o sea, estoy haciendo bifurcación de acuerdo con el producto. las telas serían renderizadas con IFs, digamos, ¿no? tipo, el producto tal va a renderizar esas telas o esos IFs y el producto tal va a renderizar.
	Teóricamente debería ser parametrizable, no necesariamente IFS. Pero por una V1 da para seguir así. Cuando ustedes puedan colocar un Homecast, ahí ustedes van a entender las diferencias, y ahí ustedes van a tener que hacer las parametrizaciones. Entonces, yo no haría un Overengineer ahora en el componente.
	pensando en hiperparametrización, sería que no sabes ni cuáles son las parametrizaciones todavía. Pero solo toma en consideración que HomeExch va a entrar en el mismo codepase.
	Pero pensando en el app, ¿vamos a tener un app por producto o por operación?
	Porque hoy está el web, si no me equivoco, está en autoact, ¿verdad? Sí, solo en autoact, eso mismo. Eso no es autoact, ¿verdad, Aurelio? ¡Gracias por ver el video!
	una jornada de auto y una jornada de home. Y ahí dentro de él yo tengo los componentes widgets siendo renderizados de acuerdo con el testador. Dentro del widget, es el mismo widget tanto para auto como para home. o consignado, es lo mismo, o sea, yo tengo una variación dentro de él, de acuerdo con el producto, haciendo ajustes de parametrización.
	Y las rutas únicas para renderizar el Widget, de acuerdo con Auto Equity Home, etc.
	En ese punto ahí, lo que pega aquí va a ser el flujo, porque con el First Loan, esta tela aquí ya va a la biometría si no me equivoco. Pero eso tiene que ser el orquestador, no es la pantalla. Sí, entonces aquí necesitamos crear algunos otros pasos para mostrar estas pantallas.
	¿Esta especie se realiza después de la biometría? No. Desde el momento en que está aquí, es secuencial. Parece que es de otra especie. Si es secuencial, todavía es parte del mismo widget. Entonces, no hay un encuestador. Estoy aplicando el simulador, lo confirmé y avanzé.
	Ahora hay que pasar a la biometría. Quien decide pasar a la biometría o la mutoscopia, es el orquestador quien decide. No estoy orquestando telas. La cuestión es la macro-tarea para el usuario, ¿no es así? Sólo reaccionando a esta parte, Marcelo, me demoré para aprender a decir Marcelinho. Por ejemplo, oferta. Oferta es un step macro, como Aurelio comentó. Es Proposal Choice.
	Pero dentro de vuestro escopo, necesitas mostrar diversas etapas. Eso es dentro del component, del widget que va a tratar eso, y solo va a finalizar este step macro. después de que el cliente, de hecho, termine su propuesta. En nuestro caso, lo hacemos ya en la primera pantalla, donde ustedes tienen algunos pasos para seguir.
	Así como ocurre en la biometría. En la biometría hay reconocimiento facial, la primera tela, que es una tela de instrucciones.
	El orquestador no gerencia eso, ¿verdad? ¿Correcto? Sí. ¿El mismo PEF? El mismo PEF principal, sí. No significa que el PEF final, donde tengo tipo barra biometría, barra document, yo no pueda tener por ejemplo barra primera oferta, barra reestructuración, barra top up. Podría tener algo en ese sentido.
	Sólo que el codebase, donde este componente está inserido, que es el Custom Journal Web, su jornada es la misma, su deployment es el mismo, independiente de la operación que estoy haciendo allí. Top up, alteración de datos de limpieza, cosas del tipo.
	No hay aplicación isolada, es la misma aplicación, ¿verdad? Es la misma aplicación, sí.
	¿Ves alguna diferencia, al menos en los packages, Aurelio? ¿Ves un package solamente para el top-up, para que podamos isolar? separar las responsabilidades mejor. Esa dicotomía la tenemos que cambiar un poco, la restitución y esas cosas. Sí, pero en general no hay ningún relapse, creo que todo el mundo está hablando mal. Entonces, la restitución es una brancha de top up y otras cosas también. Es eso, que ella va en el futuro...
	Cualquier otra cosa que no es first loan es reestructuración. Cualquier alteración en el contrato de la persona es una reestructuración. Perfecto. Yo creo que first loan va a cambiar a reestructuración. Hay ese concepto también que no hemos hablado, ¿verdad? ¿Con qué se trata? No, no, es solo cambiando, normalizando los nombres, ¿verdad? Hablemos de estilo, pero...
	sería estructuración de facto, una nueva operación.
	Aquí no hay tanta confusión, pero puede ser cambiado.
	Pero solo quería cerrar aquí para que podamos entender más. Está claro que no vamos a crear un nuevo deploy de auto-racket y top-up. Estamos hablando solo del widget y de etapas en el orquestador. Si aún no prefieres crear una aplicación que sea destinada a la reestructuración, que abran de top up y todo eso, Aurelio. Sí, la misma aplicación.
	Bueno, auto-action aún, auto-action aún. Entonces, bien. Y ahí se pueden distinguir, pueden ser eventos y demás, eso debería estar parametrizado en los eventos, ¿no? Solo una última cosa, hoy el control de fluxo está con el Product Type filtrando los steps de la LAP por Auto Equity.
	Marcelo, dijiste que querías crear un nuevo Product Type, entonces... Product Type es el mismo, sigue siendo... No, es el mismo, es la operación. como si fuese un fuego. Ah, entendí. Disculpa, es otra cosa que yo también no entendí. Bueno, creo que quedó claro. Después hablaremos más.
	La opción considerada es esta de aquí, que es de facto mantener el producto al suelo. Pero si empezamos a entender, aquí hay un contexto, ¿verdad? Y en este contexto hay operación, que es forzador y reestructuración, y dentro de reestructuración puedo tener financiamiento, aditivos, negociación.
	Es lo que hemos estructurado en Microsoft Toolkit y en Google. Todo este plan es aplicable todavía. Sí, creo que sí. Todo está bien utilizado. ¿Va a ser el único datadog? ¿O solo controlas los widgets? y el orchestration lab está con nosotros, así que el dominio de cómo el control de fluxo funciona.
	E beleza, acho que é mais estruturar aí de novo. Eu vou ler de novo isso aí pra ver se tem alguma mais alguma observação, tá? Eu vou pegar só a hora aqui rapidinho.
	Hoy en el Flux de First Law, viene del líder de Form y ellos hacen la llamada directa a este componente, que es el autor que lo hace.
	Lo que hemos cambiado un poco es que cuando se presenta el cargo en el Despo, él hace la llamada para... por Jordan, que va a llamar a su BFF y llamar a otro antilobos, no ten problema.
	No, no, ahí puede ir, puede seguir.
	El front-end va a empezar a crear LAP, ¿no? Básicamente. Él empieza la intención de crear LAP. Eso. Pero ahí va contra lo que Orale había pedido, ¿no? Para ser agnóstico a la entrada. No, pero la entrada va a ser aquí. Pero la entrada va a ser en la tuya que te los de ahí, Renato. El fonte solo propaga request. Hasta ahí.
	Es porque el front-end aquí tiene su BFF, ¿no? Entonces, no estamos pulando a él para llamar directamente a Skaden. Podría tener aquí el BFF móvil haciendo la llamada para acá.
</content>
</page>
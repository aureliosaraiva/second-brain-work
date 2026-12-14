Here is the result of "fetch" for the Page with URL https://app.notion.com/p/36fed3be185b8026976ade373454c8a4 as of 2026-05-29T18:03:59.089Z:
<page url="https://app.notion.com/p/36fed3be185b8026976ade373454c8a4">
<ancestor-path>
<parent-page url="https://app.notion.com/p/36fed3be185b8088bef5f664688ee254" title="Taller de Instalación del Starter Kit — 29/05/2026"/>
<ancestor-2-data-source url="collection://18172b5a-3b07-4f76-81fa-c22cc957df2d" name="Reuniões"/>
<ancestor-3-database url="https://app.notion.com/p/66e295efafc84eedbcfcd9172958c585" title="Reuniões"/>
<ancestor-4-page url="https://app.notion.com/p/3d3ed3be185b8109bcb8c6a5ec7fc278" title="Gravações de Reunião"/>
<ancestor-5-page url="https://app.notion.com/p/3d3ed3be185b816892d2ffde5e6875b7" title="Creditas"/>
</ancestor-path>
<properties>
{"title":"**Taller de Instalación del Starter Kit** <mention-date start=\"2026-05-29\"/>"}
</properties>
<content>
<empty-block/>
	### Resumen del Starter Kit
	- El Starter Kit es un conjunto de herramientas, skills, agentes y plugins desarrollados por la fábrica para facilitar el inicio en el nuevo flujo de trabajo con IA [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80d3afcce13ac01d7d7c]
	- Objetivo: configurar el ambiente con lo mínimo necesario para trabajar, permitiendo abrir un repositorio y comenzar a trabajar inmediatamente [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80d3afcce13ac01d7d7c] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e5b8f0cf3c13ac5b61]
	- Diseñado con mínima fricción posible para el usuario y facilitar la adopción [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e5b8f0cf3c13ac5b61]
	- Utiliza Alfredo (iFredo) como herramienta para instalar y configurar automáticamente los componentes mediante "presets" (recetas de instalación) [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b808cbb8ffb9c54d9b048]
	### Componentes Principales
	- **Plugin de Cloud Code**: Plugin del marketplace para integración con el IDE [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b802ab91cc533b26f42c8] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80839797dbc86dd840d4]
	- **RTK (Economía de Tokens)**: Herramienta opcional pero altamente recomendable [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8058902ffabaf17b6f57] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b806b84c3d11c659199c4]
	- **PyomPing**: Componente opcional que notifica cuando el código termina una tarea [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8058902ffabaf17b6f57]
	- **CaveMemory**: Configurado para hacer compresión de prosa en modo Ultra [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80598800e75a85e403ab]
	- **Dependencias base**: Node, Homebrew (en Mac), y otras herramientas mínimas para desarrollo [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8071a32df85e7783e429]
	### Proceso de Instalación Demostrado
	- **Paso 1**: Instalar GitHub CLI y autenticarse [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80808f33d2d74e079f6b] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8021a9bdd4c34ea12952]
	- **Paso 2**: Clonar el repositorio de presets [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e8a67fd382ac61a3a6] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b802eb677d3730fb7afcd]
	- **Paso 3**: Instalar iFredo mediante `cargo install` o binario pre-compilado [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b801193afdf0af28e614b] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b807a9a15c78cb8dec6d8]
	- **Paso 4**: Ejecutar snapshot antes de aplicar presets para respaldar configuración actual [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b804c9e8cd988eb56bd1d] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b809aa8a5cfe9da525d8c]
	- **Paso 5**: Aplicar el preset baseline que instala todos los componentes [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8071a32df85e7783e429] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e282c2c6ec47889a86]
	- **Paso 6**: Validar la instalación verificando MCP con comando `cloud` [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8043a18ced4b103a4093]
	### Problemas y Soluciones Identificados
	- Soporte para Windows está en fase experimental, algunos errores de parsing reportados [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e7a099df384921136c] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8096af4eedca43305967] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b802a877dd0e24bd93619]
	- Cloud Desktop requiere validación adicional, aunque los plugins aparecen correctamente [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80ddb111e1ff586a0861] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b807b990bd62b1489cd7e]
	- El preset baseline asume una máquina "limpia" sin configuraciones previas [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8071a32df85e7783e429]
	- Posibilidad de crear presets más minimalistas para usuarios con ambiente ya configurado [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b804c8d03f5c6fce27299] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80598800e75a85e403ab]
	### Opciones de Personalización
	- Se pueden crear presets específicos por equipo, tribu o contexto [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80cc968bd5ec842e987b] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80de804ed45242477c14] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80749367eb4aa49965a7]
	- Flags disponibles para instalar solo componentes específicos (skills, hooks, settings, tools) [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80dea111d68d0be4fd86] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8001ab1ec8f07e639282]
	- Los presets pueden extenderse unos a otros (ejemplo: AI Factory Experimental extiende AI Factory Baseline) [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8004aa17e0e5662288a0]
	- Posibilidad de crear snapshots y restaurar backups de configuraciones [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b804c9e8cd988eb56bd1d]
	### Discusión sobre Herramientas y Plugins
	- Plugin Agent Harness vs Superpowers: ambos son válidos, pero Agent Harness está configurado específicamente para el estándar de Creditas [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b808ca4c3fcdd37441c93] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80ce8abaf62cf52119d7] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80a39fdbd9e88a3a7df8]
	- Uso del comando `ai-context` recomendado para mantener homogeneidad en la generación de documentación ([cloud.md](http://cloud.md) y [agents.md](http://agents.md)) [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8057aa33e2ac515a9a98] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e7b94df283ca553cf6]
	- Para contextos específicos (como Terraform en Foundation), pueden ser necesarias configuraciones adicionales [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80e7b94df283ca553cf6] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8040ba8dff4f29522078]
	### Recomendaciones de Adopción
	- **Altamente recomendable** cambiar el modelo de trabajo para que todo código sea desarrollado con IA [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8056a5a7e94d2e29b282]
	- Enfocarse en descubrimiento, trade-offs y mapeo de oportunidades en vez de escribir código manualmente [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8056a5a7e94d2e29b282]
	- Las labels de PR se insertan automáticamente vía Pull Request Analyzer basándose en commits y co-autores [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80f9babdda4cdd96b6de] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8032b18be850fd05f4c0] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8072b18aef0c1edf4db5]
	- Seguir los Git standards definidos en la ADR, incluyendo commit trails [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8072b18aef0c1edf4db5] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8057a08cf7b40b481b93]
	- No sobreescribir las instrucciones de trails a nivel de organización en configuraciones personales [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b808fb02be326e4a0223a] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80189e84f1c74404d341]
	### Configuración de Repositorios
	- Cada equipo debe organizarse para configurar los repositorios de su contexto [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8018bea2c964eb41b9ae] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8050abe3d0a306653c1b]
	- Herramienta "Gita" puede automatizar comandos en múltiples repositorios simultáneamente [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8063862dec37c9364696] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80c2a5fed9b8d02b6e1e]
	- Configuración de repositorios consume tokens y no se hace frecuentemente [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80ba9db6ea062ac7f1c7]
	- Importancia de mantener consistencia usando comandos estandardizados en todos los repositorios [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80688daef89f7ab72d36]
	### Gestión de Skills y Contexto
	- Problema identificado: Cloud puede cargar skills irrelevantes basándose en matches de palabras [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b800ab0f5cf3d347b68cd] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80a4b844edf57e0bbda8]
	- Solución potencial: herramienta "Ensemble" para crear espacios virtuales y seleccionar skills específicas por contexto [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80309d0bcd6a91f85d33]
	- Alternativa: crear presets que activen/desactiven skills según perfil de trabajo [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b803fb2b2f31c7de63ca1]
	### Action Items
	- [ ] Crear canal de embajadores para compartir experiencias y apoyarse mutuamente [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80a29b85e5fd8eb24855] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80dda651f55252d6a7e0] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b803fa706c554afe43dd2]
	- [ ] Equipos deben organizarse para configurar repositorios de sus contextos [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8018bea2c964eb41b9ae] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b8050abe3d0a306653c1b]
	- [ ] Evandro y Aleph: actualizar documentación para soporte de Windows [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b800d9e3fc5590858b97e]
	- [ ] Usuarios: ejecutar comando de snapshot antes de aplicar presets para respaldar configuraciones [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b809aa8a5cfe9da525d8c]
	- [ ] Evaluar creación de presets minimalistas para usuarios con ambientes ya configurados [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80598800e75a85e403ab]
	- [ ] Validar funcionamiento completo en Cloud Desktop [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80ddb111e1ff586a0861]
	- [ ] Embajadores deben fomentar adopción del Starter Kit en sus equipos [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80dda651f55252d6a7e0]
	### Mensajes Finales
	- Los embajadores fueron seleccionados para fomentar la adopción entre los equipos [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80dda651f55252d6a7e0]
	- El equipo de Factory (Evandro, Aleph, Feu, Sony) está disponible para apoyo técnico [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b803fa706c554afe43dd2]
	- Objetivo: transformarse en profesionales que descubren, arquitectan y pilotean la IA para trabajar en conjunto [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80c2a0e4c60719cac9d5]
	- Meta para el segundo semestre: tener el máximo posible del código generado a través de IA [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80c2a0e4c60719cac9d5] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80caba4bef1f240ffb55]
	- Mensaje de comunidad: contar unos con otros en este proceso de cambio [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80439beeecd2e090bb4c] [^https://www.notion.so/36fed3be185b8088bef5f664688ee254#36fed3be185b80caba4bef1f240ffb55]
<empty-block/>
	<empty-block/>
<empty-block/>
	¿Cómo prefieres a Sony, Evandro o Aleph? ¿Queréis instruir a Tom? ¿Compartirá la pantalla o algo así para que podamos... Vamos a tomar una temperatura aquí. Chicos, denle una reacción, un aplauso, un like. Quien ya instaló el starter kit, ya cambió los presets, hizo algo en ese sentido.
	Yo diría que hay un tercio de la audiencia que ya tiene algún contacto, pero no todo el mundo. Bien, entonces creo que... Sobre el Starter Kit de hoy, perdón, déjame mover la cámara. Entonces creo que vale la pena hablar un poco de lo que es el Starter Kit, de lo que nosotros...
	Busca alcanzar con StarterKit. Bueno, StarterKit básicamente fue un conjunto de herramientas, skills, agentes, plugins, todo lo que hemos desarrollado en la fábrica. para tener un comienzo dentro del nuevo flujo de trabajo. Entonces la idea es que usted coja ese kit, lo instale, y ya voy a hablar de cómo hacerlo, y Aleph también puede dar más detalles.
	Y una vez que el kit está instalado, ya configura su ambiente con lo mínimo que se necesite para trabajar. Y en teoría se puede salir de allí, abrir una isla de Gira, clonar un repositorio o entrar en un repositorio de servicios acreditados. y comenzar a trabajar. Fue hecho para ser pensado con un mínimo de fricción posible para el usuario y para facilitar la adopción. Él usa una herramienta
	para hacer un parche de una lista de herramientas, plugins y cosas que vas a instalar dentro de tu ambiente. Y así, siguiendo las recetas que hay en este archivo, va instalando y configurando para ti. Aleph, ¿tú tienes fácilmente cómo demostrar más o menos el preset del Steadier Kit?
	¡Suscríbete al canal!
	¿Puedes hacer el compartimiento?
	Ah, consigo, sí, sólo un minuto.
	Es una sugestión personal, principalmente creo que Washington puede compartir, ya que es nuestra cubana, y el personal también, así que intentando configurar también. que van a ser los primeros, y después van a tener que hacer lo mismo con cada uno de los cuartos. Creo que es un buen direccionamiento.
	Cosa de 2, 3 minutos y después a gente fazia con todo.
	En mi caso, la idea sería instalar el starter kit, como el mío ya está configurado. mandarle a ejecutar el circuito para configurar el cloud pool. En teoría, no debe alterar el seu, ¿no? Bueno. Vamos a intentar seguir el tutorial aquí. El primer paso sería instalar este REP que tengo aquí, que es la documentación, que es el Aifredo.
	Yo pensaba que me iba a quitar.
	Pero si vas a seguir el paso a paso, creo que es mejor ir con el tono directo, ¿no?
	Entonces, quién va a ser el primer cobaye, compartan la pantalla y abran el repositorio para nosotros. ¡Bien! ¡Puede pasar aquí! Yo ya había visto a Aifredo, inclusive de Acreditas, cuando estaban... Básicamente, estaban validando y yo instalé via MISI ya. ¿Es la misma cosa? ¿Va a dar bien? Sí, es la misma cosa.
	Bien, no voy a entrar en la parada de Mise porque no todo el mundo está usando aún, pero sí, se puede instalar. Fue pensado para ser lo más simple posible. proceso de release de él también para ser compatible. Vale. ¿Tenemos que hacer el cloning del Rappler? De hecho, vamos allá. Vamos a comenzar por el topo de la instrucción. ¿Tienes GitLab CLI instalado? Sí, sí.
	Bueno, estás usando Linux, Mac, ¿está bien? Entonces, imagino que ya has logado a VideoBCLI. Sí, sí. Ah, no, VideoBCLI, creo que no lo tengo. ¿Puede usar el comando que está en el guía? Exactamente eso.
	¡Gracias por ver el video! ¿Alguna cosa acabó mal?
	¿Dices que copiaste? Le di un apt-get update y luego intenta dar un install en el GH. No funcionó. Le di un install primero aquí y se fue sola. No sé, puede que esté rolando.
	No vi si el comando está certo, no lo vi. Es solo para dar las dicas a la gente que no lo vio.
	¡Gracias por ver el video!
	Un saludo.
	Una cosa, el GitHub CLI Authentication, por padrón, asume que no tienes una llave ya en la cuenta de GitHub y él me que faz isso pra você, se tu continuar ele vai subir essa chave de novo pro git Ah tá, pera, então... Eu cancelaria e comece de novo
	Si el no abre, abre el navegador y inputa el código para nosotros.
	¡Gracias por ver el vídeo!
	Gracias. Gracias a ustedes. Gracias. Gracias.
	¡Gracias!
	¡Gracias!
	¡Hasta la próxima!
	Yo creo que ese código está en Terminal. Sí, está en Terminal. Es el código de Terminal. No es OTP.
	¡Gracias!
	Autenticación de tres factores, ¿no? Casi. Seguridad en los CEPs es muy importante.
	¡Suscríbete y activa notificaciones! Bien, ya está logado. Volteando al starter. Verificar el repo. Bueno, primero es para ver si está con acceso o si comentamos algún engaño y el repositorio no está disponible.
	Un saludo.
	Sería MISI, instalé hace poco tiempo MISI. MISI, install... Install o se puede usar MISI use-g, que de ahí ya va a colocar la versión de Rust que usted va a echar como padrón global. que no tiene ninguna diferencia. Sería use-g use-g a irust y arroba latest, por ejemplo, y comienza la última versión.
	Tal vez sea bueno ponerlo allí. Tengo casi la certeza de que instalé directo el binario del repositorio con MISI.
	Creo que fue algo como creditas barra ifredo, algo así, ¿sí? Sí, hay dos terminales.
	¡Gracias!
	¿Tienes alguna permisión en tu... en tu pasta de usuario? Bueno, muestra la instalación por el comando que está en la boca. Gracias. Gracias. Gracias.
	Después se briga con Mizen.
	Voy a seguir con la instalación estándar.
	¿Dijiste que tuviste un problema en la playa? Puede ser que este... Este... No, todavía hay. ¿Quién se tomó el link? En cuanto yo lo voy a instalar ahí.
	Déjame ver aquí, pero fue fail to parse. ¿Creen que los presets experimentan en Windows?
	Él instaló algunas cosas ciertas, pero me dejó este error.
	¡Gracias por ver el vídeo!
	Mmm... Windows Experimental.
	¿Puede continuar con el paso a paso? No, no tiene nada que ver. Recomiendo que se ejecute el siguiente comando en la pasta donde se guarda los repositorios.
	Hasta aquí el vídeo, nos vemos en el próximo vídeo, ¡hasta la próxima!
	¡Gracias por ver el vídeo!
	cargo listo
	Un saludo.
	¡Gracias!
	Una vez instalado a Ifredo, que lo tive disponible en su app, se puede ejecutar de cualquier lugar.
	Hola Fander, una pregunta rápida aquí, estoy en el paso 2 que es para clonar los repos de Breset y estoy dentro del Paso 1 se concluyó dentro de la pasta del Aifredo, ¿correcto es ejecutarlo en el Aifredo mismo o puedo volver a raíz para bajar? Es que aquel cargo install pet va a instalar el Aifredo dentro de la propia pasta del proyecto.
	Si no me equivoco, hay un Makefile, un Makeinstall que te va a dar a Aifredo en este camino.
	Ah, local... Só que no é um caminho padrão que todo mundo tem no pet, tá? Então por isso que eu nem... não entrou uma documentação ali. La pregunta es relacionada al clone del rap de Presets, una vez que el paso 1 se concluyó dentro del directorio de Alfredo, que Washington va a concluir.
	¿Deberíamos hacer el clone allí mismo, o deberíamos volver a la pasta del workspace que usamos, y si no hace diferencia? Yo recomiendo hacer esto aquí. Si él encuentra a Alfredo en su camino, cuando esté configurado, no importa la pasta que tú ejecutas, ¿de acuerdo?
	Ahora, si no lo encuentras, tendrás que estar en la misma plaza en la que Binart lo ha localizado.
	Puedes hablar, Jonas. Alejandro, ¿has intentado probar el Dandelion Windows? Bueno, hay un preset que, por lo que Ingrid me está mostrando aquí... Tengo algunos errores de par en el, pero había hecho uno, que estaba para probar en la máquina virtual, que en teoría instalaría todo también.
	no el starter kit que Aleph creó, era un paso antes de cuando yo estaba testando en todos los sistemas el iFreddy Presets. Entonces, en el repositorio, si usas el iFreddy Presets Support Tooling, Hay un perfil llamado Windows Experimental, pero allí hay cosas que no están en Starter Kit. Entonces, en teoría sí se puede, pero yo tendría que probar la fórmula que todavía no he probado.
	Porque yo convertí este starter kit y lo estoy convertiendo todo para instalarlo aquí en Windows, para usar IBM. Entonces es cuestión de si en el fondo va a funcionar o no. En el fondo debería funcionar, porque hay suporte para Windows también. El preset tiene una lista de métodos de instalación.
	y da target a un determinado tipo de sistema, Linux, Windows o Mac. Entonces, hay algunas etapas en las que se puede decir que en Windows se ejecuta este comando cuando se va a instalar esta parte del kit, este elemento. Entonces también se puede configurarlo. Está bien. Estoy rodando aquí y probablemente voy a actualizar la documentación después. Bien. La gente que usa Windows también.
	más o menos más de 12 personas. Y yo también consideré que en Windows puedes tener varias maneras de instalarse dependiendo de si tienes acceso o no a Admin. Entonces, puse un método de instalación de Scoop. que es Userspace, y Winget también, pero varía de acuerdo con el usuario. Perfecto, inshallah. Puedes hablar, Aurelio.
	no sé por qué no pasé por este punto de instalación, prácticamente son las dependencias para el plug-in del Cloud funcionar. ¿Qué es realmente dependencia?
	¿Por qué? Porque, por ejemplo, yo instalé directamente el plugin y estoy usando. Yo no necesité hacer ninguna instalación. Claro, yo tengo un montón de otras cosas instaladas aquí en mi ambiente ya. Entonces no está claro para mí realmente qué son las dependencias, porque ahí podemos separar los dos momentos, qué es la dependencia y qué es la situación pública, porque a veces yo tengo un montón de setups ya preparados, técnicamente.
	Sí, es por eso que la idea del preset es tener esta flexibilidad, pensando en este perfil en específico que estamos instalando aquí en la documentación, considerando que no tienes una situación como la tuya, ya todo pre-configurado, rodando bien. Para la gente que lo tenga, el preset será básicamente un marketplace adicional en el Cloud Code y instalar el plugin.
	Básicamente eso. Entonces el preset tendrá 15 líneas. No tenemos ese preset creado todavía, pero podemos ponerlo. Porque dentro de este starter kit, estábamos incluyendo también el Pyomping, Tal vez mucha gente no va a querer usar, porque no va a querer el ruido del piano gritando cuando el código termina una tarea. Teníamos RTK, que es para economía de tokens.
	Y tenemos también cualquier otro aquí, el Caveman, configurado ya para hacer compresión de prosa en modo Ultra. Si no quieres esto instalado, hay que crear un preset separado con un circuito más enchuto, que es el mínimo mínimo mínimo, y podemos recomendar esto para si tienes todo configurado y no quieres interrumpir la instalación.
	Otra cosa que Alfredo da para hacer es crear un snapshot de su configuración actual, justamente intentando no suceder lo que sucedió con Manuel, que fue a testar el preset y destruyó su configuración, no tenía una copia. Entonces, él hace un tarball de .cloud y lo salva en un repositorio de backup de Aifredo. Entonces, si algo sale mal, se desconfigura, se pierde su trabajo, al menos se puede restaurar el backup.
	Es que, como comenté, yo solo instalé el plugin del Marketplace, el nuestro, y estoy usando, ¿no?
	porque todo mi set-up está comentado en mi git personal, que hace la instalación de todo automático. Por ejemplo, instalar el startkit aquí es una sobreposición de lo que tengo de estructura padronizada. Es bueno dejarlo separado porque a veces parece que necesitamos instalar todo lo que necesitamos aquí, hacer todo el proceso, pero en realidad solo podría instalar un plugin en el Cloud y debería resolverlo. Para mucha gente, ¿verdad? Entonces necesitamos desarrollarlo y tenemos esa dependencia.
	Así el AI de Github es casi necesario, prácticamente, no hay mucho que escapar, pero ok, ahí tenemos los ítems opcionales que es el RTK Tiene un RTK, un KBM y todo más, entonces eso es opcional, no es requirement para leer, o sea, es altamente recomendable que usted tenga, pero no es un prerequisito.
	Bueno, es eso mismo. Hasta hoy tenemos solo una pasta, básicamente, de iFactory, con todos los presets que hemos testado allí adentro, pero la idea es que los equipos puedan crear sus propios presets de acuerdo con la necesidad, y decir, no, aquí lo mínimo que se necesita es solo el plugin y tal.
	Y el preset del Baseline fue pensado para una maquina cerrada también, ¿sabes? Como, po, acabé de recibir el Mac, no tengo el Brim instalado, no tengo el Node instalado, no tengo el Mesa, no tengo nada. Entonces verifica si estos tipos están presentes o disponibles en el patch, si no lo están, lo instala, y después de instalar estas dependencias mínimas de un dev, que sería un node, un host, un homebrew,
	en el caso del Mac de gerenciador de pacotes, ahí instala las cosas que configuramos en el kit. ¿No? Puedes hablar, Paulo.
	Hola chicos, hola Evander, buenas tardes. Y es lo que Aurelio estaba diciendo, de repente no quieres instalar todo, solo quieres una cosa u otra. Entonces, para nuestros casos, donde ya tenemos un ambiente, Tal vez lo más sugerido, y no sé cuál es su idea al respecto, es usar un profile diferente de OpenCode o de Cloud para instalar el ambiente de Aifredo entero allí adentro y luego poder cambiar de profile conforme sea necesario.
	¿Qué piensas de esto? Sé que hay esta opción, pero nunca la he usado. Antes de ejecutar esto, mi amigo joven, haz esto por nosotros, ¿vale? Puedes usar este botón aquí y poner cualquier nombre de tu backup, porque si no, no sé cómo va tu configuración, para quien esté compartiendo la pantalla.
	Entonces, en caso de que algo vaya mal, no pierdas tu configuración actual. Aún no, porque originalmente habíamos escogido OpenCode como herramienta para dar soporte primario, pero hubo un problema legal con OpenCode, y OpenCode básicamente tenía que dejar el acceso a...
	la asignatura de Max y de Tim, y fuimos obligados a emigrar exclusivamente por Cloud Code. Tengo la intención de dar apoyo a OpenCode en algún momento, pero por ahora no tenemos la capacidad para soportar las dos herramientas oficialmente. Está bien, ya respondió. Gracias. Voy a aplicar los preceptos.
	¡Gracias por ver el video!
	¿Tienes un comando de SYNC?
	Yo acho que pronto, ¿eh?
	Bueno, está preguntando si quieres instalar RTK, cómo ejecutaste el Headless, que es Cuando instale las herramientas, hará un prompt para preguntar si quieres instalarlo. Si vas por el camino de la TUI, que no vamos a entrar aquí en este momento. Ahí él va a hacer un pre-compute de todo lo que va a instalar, y si usted da un ok, va a instalar todo sin confirmar contigo.
	¡Hasta luego!
	Inclusive, obviamente voy a tener que mexer en este D7 que está instalando todas las No necesariamente. Es verdad. Es como la habilidad del Lib System Trampolines. ¿Quién está desarrollando un aplicativo para MacOS en este momento? Ninguno, ¿verdad? Eso fue solo un test que yo estaba haciendo.
	Después voy a tener que limpiar esto. Bueno, la instalación de RTK funcionó. Voy a poner más de CaveMemory también. Evandro, tres cosas. La primera de ellas yo creo que era bueno colocar aquel comando de Snapshot Pero una duda que me iba a preguntar, en este caso, usted conoce a DevExperience Foundation, ¿no? Hacemos algunas instalaciones a través de Makefile con...
	Haciendo CP de cosas y tal, ¿crees que vale la pena cambiar para un preset de Ifredo? Y hacer, además de la instalación del preset tipo base... con un preset, por ejemplo, de Foundation? Creo que da. Inclusive, da para extender presets. Puedes poner un mínimo que instale sus dependencias.
	y ahí se puede crear un preset de foundation que solo el personal de foundation va a instalar y que tenga las configuraciones específicas de foundation, ¿entendido? ¡Bien! Si miras el preset de AI Factory Experimental, se extiende al AI Factory Baseline.
	Ponte un ejemplo de template ya.
	¡Gracias por ver el video! He aplicado los presets ya, ahora solo queda verificar los MC3. Sería entrar dentro del Cloud Code allí, dar un Cloud y dar un barra MCP para ver si le registró todo certinho.
	Esa es la misma MCP que yo debería ter tirado del preset, pero por encuentro podes colocar ahí el uso de esa MCP.
	¡Un saludo!
	Ayudaría bastante, porque lo que he percibido, no lo vi en el Cloud Code, porque es un poco más complicado de acompañar el cargamento de SQL. Pero en el club con Orc, cuando estoy usando algo allí, a veces carga skill que no tiene nada que ver, ¿sabes? Sobre el aborto, porque él comienza a dar match...
	las palabras y carrega cosas que no hacen ningún sentido para aquel contexto. O sea, cuanto más eskio tengo, más posibilidades tengo de match en la hora que estoy haciendo cualquier cosa en el terminal. y luego cargo cosas para la sesión que no hacen ningún sentido. Estaba viendo algo en cuestión de esto hace un tiempo, encontré una herramienta llamada Ensemble.
	que era justamente para eso. Usted creaba espacios virtuales allí y seleccionaba las habilidades de los agentes, qué estaría disponible dentro del contexto del cloud, y lanzaba una instancia del cloud sólo con el archivo. pero yo no llegué a desarrollarlo ni a traerlo al kit, porque no me dio tiempo, pero ya pasó conmigo también.
	Es algo que sería bueno optimizar, pero por ahora no tengo la previsión de hacerlo todavía. Lo que se puede hacer es el proceso de copia.
	por ejemplo, para replicar todo, porque la mayoría de las veces siempre va a haber un conjunto de chiquillos que nunca va a usar. Porque, ahora que tu comentas eso, da para hacer un preset que apaga todas las que usas y sincroniza solo las que tu necesitas, entonces tu vas a cambiar de perfil de trabajo y puedes cambiar de preset también.
	o crear los exports de Snapshot y restaurar ellos, que fuera más fácil. Sobre el Cloud Code... ¿Cómo así, masa? No entendí.
	Estaba haciendo una validación y tengo Cloud Desktop instalado y en la línea de comandos, Cloud, dice File not found. Estoy mirando aquí si de repente está faltando algún path o algo así. Creo que debería estar configurado después de la instalación padrón.
	De hecho, no sé por qué estás hablando. Manda el log o la mensaje que recibió después de esta acción para mí en la DM, que voy a dar una analizada.
	Sobre el Cloud Desktop, personalmente te diré que usé muy poco el Cloud Desktop y Aleph que estaba desarrollando la mayor parte del proyecto. el plugin, el preset de Starter Kit está con Linux en el momento. Hemos solicitado un Mac para poder hacer las validaciones también, pero no hemos podido validar todo en el Cloud Desktop para ver si está bien.
	está cargando las habilidades, los agentes, el plugin correctamente, en teoría es para funcionar, pero no lo hemos validado todavía. Está en el roadmap. Llegué a validar aquí en el desktop y de hecho aparecen los plugins. Ah, bueno. Un saludo.
	Bueno, ahora la instalación se termina aquí. Ahora solo hay unas partes de validación. Sí, y Aleph incluyó algunas instrucciones. Está entrando lo que Aurelio dijo. Hay un plugin de Baseline, pero no quiero ese montón de cosas. Quiero que estén solo los skills, solo los hooks, solo los settings, solo los tools.
	Tiene una flag para hacer esto separadamente en la ofrenda. Y da para combinar tools y skills, instalar tools y skills, por ejemplo.
	Así que, en teoría, el sistema de preset es para facilitar la intercambio de contexto y para que cada escuadrón, tribu o contexto pueda tener sus propios... Propios presets, varios, y este es el Starter Kit, gente, en teoría el mínimo posible de comando que se va a tener que rodar e instalar para poder ejecutarlo.
	Y hay una cosa, en el repositorio de Ifredo también tenemos las emisiones de los binarios. Si prefieres no instalar el Rust para compilar, para instalar a través de Service, puedes bajar el binario, ponerlo en tu patch y salir a usarlo. Una duda, ¿hay alguna documentación de cómo se configuran los presets?
	¿Y cómo haría para poder remover las habilidades? Ya pensando en hacer un preset de equipos y tal, no encontré en la documentación de Aifredo nuestro, en este caso. Tiene un preset que yo ya tenía configurado para hacer remoción, para hacer un factor reset de tu Cloud Code. Allí él muestra cómo hacer remoción, cómo que él hace la...
	Remoción de herramientas, desinstalación de herramientas. Es básicamente crear una receta de todo lo que harías en la mano. Porque desinstalar es siempre más difícil que instalar. Pero hay opciones allí también. él consigue tratar los comandos de remoción, y cuando usted quiera, por ejemplo, solo remover skill, solo remover plugin, ahí no necesita de comandos exactamente, usted solo especifica los nombres del marketplace o de los plugins y él hace la remoción del JSON.
	En este caso, tal vez es mejor ir por el iFrame del Cloud y hacer la remoción de lo que yo no voy a usar, en el caso de que ya tenía las cosas configuradas. Eso.
	Preguntas, galera.
	¿Alguien quiere pasar por el calvario? ¿Alguien quiere hacer la instalación en vivo? Ya instalé aquí, está bien bacana. Barra acredita en las ayudas. Ya trajo todas las instrucciones de Lifecycle. Officer Ability, Scaling, muchas instrucciones muy buenas y muy concisas también, está muy bueno, está muy bueno. Me gustaría sugerir, ¿cómo es la gente en la tumba?
	un poco de tiempo, en caso de que no tengas dudas. Si alguien se predispone, alguien que no le guste la instalación, que algunas personas no le gustaron, vamos a mirar después también. para rodar el comando en un repositorio que aún no esté con una configuración, un repositorio pequeño, tal vez, del contexto.
	para aprovechar el momento que está todo el mundo aquí y experimentar juntos.
	Tengo un que puede ser usado de ejemplo.
	Un saludo.
	¿Puede que alguien escuche a Thiago Ventura?
	¿Aquí no? ¿Dónde está mi pion-ping? ¿Dónde está el caballo de Tiago Ventura? Gracias Rafael. Saí un poco alto y vaza para la reunión.
	Un saludo.
	Estamos viendo solo una parte que creo que no es lo que estás haciendo, Tom. Ah, perdón.
	Chau.
	Un saludo.
	Tengo este servicio aquí, el email border, está recientemente utilizado. Estamos evolucionando ahora.
	Tom, creo que es válido. Ahora, si puedes, ir a la documentación del plugin, que ahí
	Un saludo.
	Mientras Tom busca, un punto que vale la pena decir es que cada equipo, cada estructura, porque también no es ideal configurar todos los repositorios de cada contexto de una vez. Pero si los equipos se organizan, el Roadmap aquí, tenemos estas actividades para hacer que van a impactar a estos repositorios, ¿no? Entonces, o hago sobre demanda, cosas del tipo, porque...
	Para que Stack funcione bien, tenemos que fundar estos comandos del repositorio también. Entonces, es más para que los equipos se organizen allí para ver cuándo y cómo hacer estos configs dentro del repositorio.
	¿Puede ir? Voy a preguntar otra cosa, en verdad. No, solo iba a hablar de mí y responder lo que Daniel dijo. ¿Puede usar Gita? Porque puedes automatizar los comandos en último secuestro. Puedes tener un setup local donde dices, miren, estos son mis setups. Y luego se mueve para todos los repositores de una vez. Es así, después pasaré la referencia aquí.
	O en Tecnevox, yo puedo pasarle para el personal. Exactamente, no sé por qué ese nombre, pero es eso.
	de forma automatizada, uno tiene que entrar en cada uno, abrir el CLI del Cloud, digitar el comando y dar el ítem de proceso. Y consume token también, y no es un negocio que uno hace con tanta frecuencia, solo si uno cambia la estructura del proyecto.
	Yo intentaría controlar este rol de la interfaz, pero voy a pasarle la referencia porque no la conozco. Pero nunca lo he conseguido. Creo que ya lo hemos encontrado.
	Gracias.
	Voy a dar una vuelta, no recuerdo recortar la cabeza. Va a venir otro chico con el mismo nombre, pero voy a pasar. Eso es lo único en lo que se sabe.
	Mi pregunta era sobre algo que Alaphi mandó aquí, del plugin de Agente Harness. ¿Cuál será su diferencia con Superpowers? ¿Han llegado a probar Superpowers? Porque yo lo estoy usando ahora en Fluxo, ¿no? No sé si debería empezar a aprender este otro. o si es solo una recomendación.
	En mi opinión... ¿Quieres responder, Iván? Puedo hablar después de cualquier cosa. Bien. El plugin está basado en SpecDrive Development. y la mayoría de estos otros plugins también. Entonces, el core en sí puede ser que sea igual. Pero este plugin es un poco configurable. Por ejemplo, la parte de PR, el comando de PR. Él llama a una función configurada para créditos aquí.
	Entonces, puede ser que vamos agregando cosas que son repetitivas en el contexto de las creencias. Pero, como Aurelio ya afirmó, el uso de este plugin no es obligatorio. Pero un teste y una adaptación, tal vez ustedes puedan cambiar para ello, si se sienten mejores.
	que está testando varias soluciones, pero no sabe exactamente cómo es que las cosas funcionan que es un negocio así, con un pipeline ya redondo gente, está en el padrón de Harness y de Greditor Este es el punto. Y esto es lo que necesita estar bien alineado. Inclusive, este es el principal punto. En el día a día. Es usar el proceso de crear código a través de punguinis, muy parecido con este de ahí.
	Bueno, en esta línea, ¿pero yo ya tengo todo funcionando como necesito? No necesariamente, la única cosa que, hasta el momento, en el canal, que vamos a adoptar el formato de documentación y de generación de Cloud MD y de Agents MD que está siendo soportado allí en el contexto AI.
	Para que tengamos una masa homogénea de cómo generar, qué generar, qué incluir, cómo incluir en este tipo de archivos, es bueno, al menos, que estés usando el comando ai-complex. Pero voy a dar un ejemplo de Cross, específicamente el personal de Foundation. Es común en el día a día que tu te muevas con Terraform, pero nada en este kit.
	fue hecho, o instalado, o configurado pensando en mexer con Terraform, ¿entendió? Entonces, muy probablemente, estos comandos que nos dijeron aquí, caray, ¿van a funcionar en aplicaciones relativamente genéricas? Sí. pero no te darán el mejor resultado para trabajar con Terraform, con Terragrant, con Cloudflare, directamente con API y todo lo demás. Entonces, en este caso, no veo ningún problema en que tengas Superpower instalado o cualquier otro plugin desde que haya sido...
	al menos vetado, avaliado por el equipo de seguridad, para decir que está tranquilo, no hay inyección de prompt, no hay cargamento de herramientas externas, nada de ese tipo. Entonces, en este momento, es más una recomendación, como Aurelio dijo, no sé qué hacer, estoy perdido.
	Comienza por aquí, ¿entendió?
	Eso es lo que yo pienso, porque si vas a entrar en un repositorio y necesitas dar un inicio en el contexto básico del repositorio
	Si cada uno utilizaba un padrón, no tendríamos consistencia.
	Y otra cosa importante, cuanto más gente esté usando, más podemos tener feedback, contribución, de mejorar y también de pegar. casos así extremos o de ponta que a gente no llegó a incorrer en el momento, ¿no? Entonces, porra, pero yo estoy usando el iContext aquí o el BarraBuild y no está dando un resultado legal.
	podemos verlo, pero si la gente no lo está usando, vamos a entender que lo que hicimos allí está bien, todo está funcionando y nadie tiene problemas.
	¡Gracias por ver el vídeo!
	Creo que hay algo en tu micrófono.
	Mientras Luis está consertando allí, quería hacer una pregunta también, que creo que fue en la cuarta fecha que se ha hablado de los equipos que usen la... workflow usando IA, discover, plan, ejecutar con IA, así. Lo entiendo también que es de acuerdo con la tarea, puede haber cosas que la persona todavía va a querer hacer en la mano por algún motivo, pero usar este framework de A para trabajar en el día a día.
	Y en algún momento recuerdo haber visto que, dependiendo del caso, creo que si AIA hace algo, por ejemplo. abren una PR y colocan labels de acuerdo para marcar que fue ella. Entonces, la pregunta que yo hago es, ¿nosotros todavía vamos a... que va a poder estar escolhiendo, qué actividades vamos a hacer con yá, sin yá.
	¿Alguna, no diré recomendación, pero alguna exigencia de nosotros, por ejemplo, tener que usar la aplicación de esta forma aquí, o es solo una sugestión? Porque imagino que ustedes también querían colectar algunos tipos de información y datos para después poder llegar y decir Ah, tenemos tantas PRs abiertas por IAP, usando esas líneas allí, y hacer algún tipo de estatística y métrica.
	¿Es una exigencia o una sugestión?
	Es decir, no es una exigencia, pero diría que es altamente recomendable cambiar el modelo de trabajo para que todo lo que necesites codificar sea hecho con IA. Porque esto genera premios, gastamos tiempo en el proceso de descubrimiento, de trade-off, de mapeamiento de oportunidades, en vez de poner la mano en la masa del código. Entonces, la recomendación es que todo sea hecho con IAM. Claro, hay cosas que no vamos a poder hacer, vamos a tener que ajustar las manos,
	Entonces, en algún momento necesitará tocar en el código, dependiendo de la situación, de la tarea en la que esté tocando. Pero la idea es, ¿cómo puedo hacer esto aquí con IA, en vez de gastar tiempo para...? escribiendo código. Sobre las labels, ellas son inseridas automáticamente. No es algo que usted va a la pull request en sí y usted va a marcar que fue hecha con ya. Eso ahí es colectado automáticamente vía pull request analyzer, que él analiza los commits que están de la branch.
	y de acuerdo con los comités de Bridge, él va a hacer las clasificaciones automáticamente con las leyes. Es decir, si yo tengo un comité con un coautor que es un agente, va a parecer que un PR fue construido con un modelo asistente, o sea, ustedes trabajan juntos, incluso si no codifican, al final ejecutan las comandos.
	Entonces hay un autónomo que no tiene ninguna interferencia de IA, y cuando solo hay un autor, como una IA, ahí aparece como 100% autónomo, entonces estas leyes también no necesitan se preocupar, ellas se realizan automáticamente. Está bien aceitado este proceso. Sólo complementar a Aurelio, que Rafa había enviado una ADR que tenía algunos Git standards, y lo que hemos hecho es colocar algunos commit trails,
	Disabilitei por hora o co-authorize do cloud, mas eu coloquei um agents.md no meu ponto cloud aonde eu tenho a... la configuración de, tipo, coloque los commit trails aquí en todo commit que usted haga. Entonces, por ejemplo, el mío hoy está un poco diferente, voy a pasar a usar el call author, pero él toda la hora está colocando esta...
	esta configuración para mí, ¿sabes? Yo mandé aquí la ADR, solo si quieren ver también cuáles fueron las configuraciones que están ahí ya para estos comités. Legal, obrigado.
	Voy a pular la fila rápida para hablar exactamente de este punto de la ING. Entonces, tenemos una instrucción a nivel de organización. en cómo estos trails y estas marcaciones deben ser hechas por el código. Pero si ustedes van allí y en su agente, en su configuración, sobreescriben esto,
	Aire no va a hacer lo que pretende hacer. Fica a dica. Idealmente, no se dice ni para ponerlo, ni para dejar ausente la información de Trejo en el comité. Y, en teoría, eso ya estará ahí. Y también hay un otro gate dentro del plugin que insere un hint, un reminder dentro de la sesión antes de hacer un comité o algo para recordar de poner el trail, además de la instrucción que ya tenemos en la organización.
	Personal, solo cortando un poco aquí porque estamos llegando al próximo límite de tiempo de la agenda. Creo que van a surgir, de hecho, muchas dudas y puntos aquí para discutir. Creo que algunos pueden ser síncronos, otros asíncronos. Estos son muy relevantes, inclusive, para que podamos conseguir una adopción correcta. Pero quería aprovechar este final, la presencia de Aurelio, de Analu, de Maçantabaí también.
	Si pueden traer algún comentario, algunas palabras sobre esta docción, el workshop que hicimos, para... En fin, para que podamos finalizar esta agenda.
	Bueno, en primer lugar, felicitaciones por el trabajo y también por quien aceptó el toque de ser el cobarde. Sabemos que a veces da un poco de miedo, y si yo hago una caja con 40 personas viendo lo que estoy haciendo. Y reforzando, creo que Aurelio ya lo dijo, comentamos ayer en All Hands y lo traeré de nuevo. Creo que cada vez más, principalmente frente a un desafío de mudanza, de novedad, que es todo esto aquí,
	reforzar que se sienta cada vez más dentro de una comunidad, que contemos unos con los otros aquí dentro de este proceso. Están empezando ahora. Está todo bien. Algunos ya están hace más tiempo. Vamos cambiando, vamos evolucionando. Tenemos este desafío, esta provocación. Nuestro objetivo es...
	Desenvolver todo nuestro código a través de la IA y cada vez más nos transformamos en aquella persona que hace los descubrimientos, que pilota, que arquitecta la IA para hacer este trabajo junto con nosotros. Y tenemos este mes con un foco en la adopción y todo lo demás para que a partir del segundo semestre, de hecho, intencionalmente, tengamos cambiado nuestro patamar.
	allí, el máximo posible de nuestro código esté siendo generado creo que me he equivocado en el portugués aquí, pero ¿entendieron? a través de la IA Cuéntenos con nosotros, con las liderazgos, con nuestros colegas. Ustedes son los embajadores. Ustedes tienen una estrella allí de ayudar al equipo, de detenerlos.
	Y no lo combiné con nadie, ¿sí? Pero voy a decirlo ahora, tal vez... Y no soy la mayor fan de crear un canal, porque nos enloquecemos, ¿no? Pero tal vez, para nuestra alegría de tener otro canal... Sería genial tener un canal de los embajadores, para que también trateis un poco de las sensaciones de los equipos, de lo que está ocurriendo, etcétera y tal, y os ayudéis, ¿ok?
	Bueno, eso es todo chicos, la idea no es tomar demasiado tiempo todos aquí. Creo que podemos crear este canal y resolver algunos puntos asíncronos. Ustedes son los embajadores, ¿no? Seleccionamos aquí, con esta idea que documentamos, para fomentar entre los equipos.
	Pero el equipo de Factory, que son Evandro, Aleph, Feu, Sony, nosotros también estamos apoyando en este punto, porque es el equipo que creó este starter kit, a ver si tienen un poco más de conocimiento medio de esta temática. Estamos aquí para ayudar también. Pero concuerdo con Paulo que el canal es mejor que ADN, porque si no, Evandro va a...
	su SNACK se va a atrasar, dependiendo de la parte de semana que haga. Vamos a crear este mecanismo.
</content>
</page>
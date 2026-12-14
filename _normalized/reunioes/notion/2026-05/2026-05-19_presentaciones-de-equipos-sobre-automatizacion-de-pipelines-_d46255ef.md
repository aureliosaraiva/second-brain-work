---
title: Presentaciones de Equipos sobre Automatización de Pipelines de Datos ‣
date: 2026-05-19
datetime_madrid: "2026-05-19 22:15"
datetime_brt: "2026-05-19 17:15"
source: notion-meeting-notes
notion_page_id: 365ed3be185b8095b894d5c4d46255ef
notion_url: "https://app.notion.com/p/365ed3be185b8095b894d5c4d46255ef"
series: Avulsa
type: Alinhamento
language: ES
topics: [IA & Agentes, Data & CRM, Contratos]
people: []
has_summary: true
has_transcript: true
transcript_words: 1885
raw: _raw/reunioes/2026-05-19_presentaciones-de-equipos-sobre-automatizacion-de-pipelines-/notion-d46255ef.md
raw_id: reu-2026-05-19-presentaciones-de-equipos-sobre-automati
---

# Presentaciones de Equipos sobre Automatización de Pipelines de Datos ‣

## Resumo

### Contexto General
Reunión de presentación de múltiples equipos mostrando soluciones de automatización y mejoras en procesos de gestión de datos, contratos y pipelines.
### Equipo 1: Separación de Ambientes y Automatización de Contratos
- **Problema identificado**: Los ambientes productivo y de homologación se impactan mutuamente durante los tests
	- Personal de producción puede interferir con tests de homologación y viceversa
	- Riesgo crítico: contenido del ambiente de staging puede subir a producción
- **Solución propuesta**: Crear dos carpetas separadas para los archivos
- **Desarrollo de agente para contratos**: Creación de agente que permite subir contratos a cloud solicitando información necesaria automáticamente
	- Incluye contratos de Role of the Trusted
	- Realiza WS-Sync del archivo YAML de Bluetooth Dev directamente a Pocket
	- El directorio de desarrollo sincroniza solo para test, requiere aprobación humana para prevenir automatización peligrosa
- **Reducción de tiempo**: De 5 horas a 30 minutos para ejecutar el proceso completo
### Equipo 2: Dag Manager
- **Tiempo ahorrado**: Reducción de cuatro días en la primera ejecución del test
- **Equipo**: Cuatro integrantes - Paula (senior), Elisana, Luz, y Mila
- **Foco principal**: Resolver problemas en la creación de esquemas y generación de contratos
- **Mejoras implementadas**:
	- Comando y prompt para crear contratos de data en tres capas
	- Generación automática en capa Rol con inscripciones
	- Inclusión de data set y data quality en los sistemas
	- Generación de las tres capas y ADEC a partir de documentación
- **Scripts desarrollados**: Auto-pipeline y generístico-pipeline para publicar documentación
- **Solución de orquestador**: Sistema que graba información de cambios y escribe SQL automáticamente (antes manual)
- **Repositorio centralizado**: Acción configurada para disparar con cada push de archivo DEM
- **Reducción de tiempo final**: De 2 horas y media a 15 minutos
### Equipo 3 (Data Platform): Automatización de Construcción de AP
- **Presentado por**: Pamela del equipo de Data Platform
- **Objetivo**: Automatizar construcción de datos de AP y scripts de steps de Yammer
- **Funcionalidad**:
	- YAML de entrada procesado por runbook con prompt
	- Permite solicitudes en lenguaje natural (ej: "test de calidad en tabla X con columna sin valores nulos")
	- Crea PR automáticamente con textos de alteraciones y envía notificación al equipo
	- Sistema de aprobación segmentado por grupos específicos
	- Nomina persona apropiada para aprobación
### Equipo 4: Unificación y External Schema
- **Proceso actual**: Creación de contrato y DAG automática, upload a S3, y ejecución dentro del contrato
- **Unificación**: A través de dos agentes de IA y creación automática de External Schema en Redshift
- **Pruebas**: Comandos de prueba creados por Claudio, incluyendo pruebas alimentarias y antibióticos antes de creación de tablas
- **Tiempo de ingestión**: Aproximadamente 2 minutos por día
- **Validación de contratos sin cluster**:
	- Imagen Docker creada para validar contratos sin necesidad de crear cluster
	- Proceso: Agregar credenciales AWS, subir Docker, ejecutar con parámetros del contrato
	- Tiempo de procesamiento: 2 minutos con 100 líneas de muestra
	- Crea datos en S3 con carpetas correctas (Mother Roper y Mother Trusted)
	- Permite validar transformaciones SQL y contratos antes de despliegue completo
### Próximos Pasos
- [ ] Automatizar envío de checks de SODA a S10 para facilitar trabajo de equipos (actualmente manual, ya está en desarrollo pero no completado a tiempo)

## Transcrição

Muchas gracias. dos personas del grupo perdieron el gol y fue el número del título. Hoy está aquí Isabel.
Y eso. ¿Y qué es lo que sucede? Hoy, el modo en que se enfrenta, impacta tanto en el ambiente productivo, como en el ambiente de homologación. ¿Por qué? ¿Cómo es hecho hoy? En la hora de subir a las 10, en la hora de hacer el test, puede estar siendo hecho tanto el test productivo, como el test de la parte de estado. ¿Cuándo la parte de estado está haciendo toda la homologación?
todo el test allí, puede venir alguien del ambiente de producción a hacer un test y atrapar todo el test que está siendo hecho. Y al contrario, el personal del ambiente productivo puede pegar aquello allí del ambiente de estés y subir para la producción, que eso es crítico.
Ahí, ¿qué es la solución también? Crear dos pastas.
¡Gracias por ver el video!
¿Sí? ¿Aquí?
de los dos archivos y salvarlo en un S3. ¡Ya puedes cerrar!
Pensando en la parte del desarrollo del contrato, como la Gabriela comentó, hoy llevamos algún tiempo creando el contrato y subiendo el E1S3, entonces tenemos que encontrar el bucket correcto, cuál es la pasta, dónde tiene que estar el contrato. La idea para ganar tiempo fue desarrollar un agente donde el ingeniero o cualquier otra persona pueda hacer subir a cloud. Este agente solicita las informaciones que necesita para poder crear este contrato.
Aquí es un print de un agente donde tenemos los contratos de Role of the Trusted. Ahí va haciendo unas preguntas de campo que necesitamos print.
Y aquí es sólo un principio del agente, el agente de bolsos verdes que nos creamos.
y que hace una WS-Sync del archivo YAML de esta Bluetooth Dev directamente para Pocket.
Un saludo
de esta conversación, esto va a un rango de desarrollo. En este rango de desarrollo, la acción hace un sync para un directorio específico, en el que este directorio es solo para test. Bueno, la abogación humana es necesaria en este proceso, automatizar un extremo puede ser peligroso, en medio de todo tipo.
La cuestión de las aulas que usted comentó, las dos aulas podrían utilizar.
¿Cuál sería la frecuencia en la que esta actualización ocurre o es ejecutada de manera manual diariamente?
¿Cuál fue el tiempo total de reducción y cuál es el tiempo completo? ¿Para ejecutar esta tarea? ¿Cuánto tiempo llevaba? Levaba 5 horas para ejecutar todo el proceso de punto a punto, todo el día. Y ahora puedo hacer este proceso en 30 minutos con una persona.
Tres minutos. Tres minutos.
Tengo que esperar el ambiente, refazarlo, ajustarlo.
Es bueno para tener referencia, es bueno para tener referencia, porque...
¡Muchas gracias!
El primero tiene un bonus a más, siempre es más difícil ser el primero. Sí, exacto. Tiene problemas serios.
Podemos comenzar, personas?
Todo bien. Yo tuve un problema. Fue el caso que vimos.
¿Ustedes dirían que esta implementación de Dag Manager depende o la usaría como, en el comienzo del proceso, lo que el equipo anterior mostró en el pipeline para la generación y actualización del contrato?
El tiempo que usted economizó aquí fue cuatro días, ¿se comentó? Sí, hice cuatro días. Cuatro días. Sí, la primera vez.
No, hoy no entendí. ¿El proceso actual lleva cuatro días? No, cuatro días es el test. Cuatro días.
Y yo fui a hacer eso la primera vez y me tomé cuatro días.
Vamos a hacer otra, voy a tocar un buracón.
¡Gracias por ver el video y por suscribirse al canal!
¡Nosotros sí!
Nuestro equipo hoy tiene cuatro maravillosas chicas. Paula, nuestra senior en generalidad de senior. Elisana, nuestra L. Luz, nuestra maravillosa C. Y yo, perfecto, Mila, voy a estar aquí. Cuando sea posible, voy a estar aquí. ¡Pero vamos!
La idea inicial que tratamos de atacar fue tratar de introducir el tema de las tierras que tenemos hoy principalmente en la parte inicial del conjunto de ciudades y en la generación de la trilogía.
También pensamos un poco en resolver el problema de la creación de esquinas en el chip como parte de nuestra maravillosa lucha.
Las principales cosas que hemos percibido durante la creación de los contratos es la primera parte de nuestro día.
Lo que queríamos de nuevo. Ya graduamos, otra vez subimos y probamos. Entonces, tuvimos que hacer una mejora en esta parte, principalmente.
Estos son diversos testes, son testes mismos que se tienen que ejecutar.
Pero básicamente, lo que hay en el video contenido, es que creamos un comando y un prompt que... que con este comando de ligero contrato de dada en las tres camadas y...
Bueno, ¿aprocho el escenario?
ya con lo que es un turno, ya en la camada Rol, y ya con las inscripciones también. Y este también de la brullage y las expresiones.
Inclusive tiene un data set, un data quality, está todo filiado en los sistemas también, en los canales.
generó un comando, el generó las tres camadas y generó ADEC. Eso, eso es a partir de la documentación que hicimos antes del...
Ahí estoy mostrando un poco, tenemos dos scripts, el auto-pipeline y el generístico-pipeline. A partir de estos dos estrips, se puede publicar esta documentación y hacer esta anunción para nosotros.
Y de ahí, para resumir, bueno, nuestra solución propuesta fue un orquestador.
cuando tenemos el caso de entender cuál es el tipo de negocio que vamos a aplicar con los fisivos en el centro.
y luego a Control, donde grabamos las informaciones de la mudanza.
en la parte fundamental. Después que él pega todas las informaciones de la modelación, esto es, con diversas instrucciones del libro, él escribe en nuestro SQL. El SQL tenía que ser escrito manualmente.
Que le atrapalló, ¿no es así? Prorrogación, gente.
Yo voy a pasar. Chaco está envergonzado.
¡Gracias por ver el vídeo!
¡Gracias por ver el video! ¡Suscríbete al canal!
el círculo de diferencia, el del frente, y hacemos una nueva solicitación a partir de eso.
Vamos con la izquierda
Y fue esto, la experiencia en la práctica de nuestra evolución.
repositorios diferentes y necesitamos duplicar estos escritos. Entonces, hicimos nuestro repositorio. pero esta acción sería la repositoria de los libros. con varios pies, entonces nuestra solución fue una acción configurada para disparar a cada punch de arquivo de DEM. Entonces, creé un arquivo de DEM dentro del Godzilla, puede ser de Blanko también, es escalable.
FlowEdit Repository. Nosotros en Data Indie Firm, tenemos un Data Indie Actions, entonces la idea es pasar ese Action para allá y usar los repositorios.
¡Suscríbete al canal!
No, usted preguntó. No, usted ya dijo. No, entonces tengo una pregunta más aquí. Hoy el tiempo de hoy es más de tres días.
15 minutos. ¿Y el tiempo anterior? 2 horas y media. 2 horas, ok.
Gracias.
Buenas noches, somos el equipo 4. Vamos a presentar. Soy Pamela, del equipo de Data Platform. Un placer.
Y nuestra idea fue básicamente lo siguiente, tomar una parte de este proceso, que hoy sería construir los datos de un AP,
los scripts que se utilizan dentro de los steps de Yammer también. Entonces, lo colocamos dentro de un yaml de entrada y a partir de eso, tenemos un runbook junto con un prompt dentro de nuestro repositorio que es ejecutado por el repositorio.
El usuario puede decir así, quiero hacer el test de calidad en la tabla X, esta tabla es una columna que no puede ver con valores nulos.
En fin, todos los tipos de síntesis que la persona puede utilizar de una forma más natural. Además de eso, él creó la PR, también, además de esta PR, construye todo el texto, cuáles fueron las alteraciones que fueron hechas dentro del repositorio y envía una notificación direccionada al Ejército.
La parte del comité envía... supongo que tenemos algunos repositorios que son direccionados a algunos grupos. Hay grupos que tienen repositorios que solo la plataforma puede aprobar, solo dentro de nuestro grupo, o solo la parte de estafas necesita aprobar.
Entonces podemos separar diferentes...
de un app y él nomea a esa persona que debe ser aprobada. Entonces creo que todo el mundo aquí sopla con eso de, gente, aprueba aquí, aprueba aquí, aprueba aquí, diariamente para seguir allí nuestro flujo de trabajo.
Bueno, aquí hay un chifle, que no es un chifle, es un chifle real o un chifle real.
Quisiera presentar como próximos pasos, sería la automatización del envío de los cheques de SODA al S10 porque los equipos están utilizando y acaban teniendo que hacer ese upload de forma manual pero ya está en la estrella para ser hecho y producido, pero queríamos traerlo aquí, pero acabamos no teniendo tiempo hábil para eso, pero sería un próximo paso para facilitar a los personas.
Los parámetros de teléfono falso son estos aquí. Vamos completando con todas las formas en las que necesitamos pasar a 10.
Ya fue organizada y persona me ayudó.
Estamos aquí más o menos al mismo tiempo, recibe la notificación de los cuatro años, es prácticamente una graduación.
Bueno, hoy vamos a ver cómo funciona. Creamos el contrato y creamos la DAG automáticamente, porque ya tenemos herramientas que lo hacen. Hacemos upload de estos archivos en S3. Rolamos dentro del contrato.
unificado a través de dos agentes de IA y creación de External Schema de forma automática en Redshift.
Hay cariño para todos los necesitos.
Y los comandos de prueba también fueron todos creados por Claudio. Entonces, él hizo primero los pruebas alimentarias y los pruebas de antibióticos para después hacer la creación de la leche en sí. Y la ingestión lleva cerca de dos minutos por día.
Es el video mostrando mi gestión.
Este es un ejemplo que hicimos con datos pasados, simulando un posible escenario como el de hoy.
Para agilizar, ya mostramos algunos datos que fueron persistidos con un point-to-point de vehículos.
Otra entrega que tuvimos fue validar los contratos de datos que generamos sin depender de la creación de un cluster. Básicamente, cada vez que vamos a testar nuestros contratos para ver si están funcionando, si están...
no se consigue más ejecución de testes. Nosotros estamos sin todo el dato, necesitamos procesar todo el dato para ver que el contrato funcione.
Lo que básicamente vamos a mostrar en el video es que creamos una imagen en Dockers
y vamos a usar nuestra propia máquina. Agregamos las credenciales de AWS, subimos el Docker, después de que el Docker suba, damos un Docker Exec y pasamos los parámetros del contrato que queremos testar. y pasa el tamaño del sample que queremos usar, aquí fue 100 líneas. Después de dar el play, va a procesar, en este caso demoró 2 minutos, hicimos un corte en el video para ser más rápido.
Y él va a crear esos datos dentro de 2, 3 con las páginas certas. Vamos a poner datos de Mother Roper y de Mother Trusted. Y también va a crear una tabela.
el contrato de datos, para que podamos validar si las transformaciones que hicimos con un SQL y con los contratos, si están haciendo sentido o no. Cuando los datos están ahí, él hizo el procesamiento, y después rodamos a Query para ver si los datos van a funcionar.
Véanlo, no dejó de aplaudir al equipo, se lo interrumpió.

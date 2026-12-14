---
title: Programa de Resiliencia e InfoSec - Revisión Ejecutiva ‣
date: 2026-05-29
datetime_madrid: "2026-05-29 17:04"
datetime_brt: "2026-05-29 12:04"
source: notion-meeting-notes
notion_page_id: 36fed3be185b80dbb644f22cad63c85f
notion_url: "https://app.notion.com/p/36fed3be185b80dbb644f22cad63c85f"
series: MR-Programs
type: Comitê
language: ES
topics: [InfoSec, Observabilidade, FinOps & Custos, MCP]
people: []
has_summary: true
has_transcript: true
transcript_words: 8056
raw: _raw/reunioes/2026-05-29_programa-de-resiliencia-e-infosec-revision-ejecutiva/notion-ad63c85f.md
raw_id: reu-2026-05-29-programa-de-resiliencia-e-infosec-revisi
---

# Programa de Resiliencia e InfoSec - Revisión Ejecutiva ‣

## Resumo

### Decisiones Estratégicas Requeridas
- [ ] Definir estrategia multi-región: Opción B (backup pasivo, RTO 4h, \$200k/año) vs Opción C recomendada (pilot light activo-activo para Tier 0/1, RTO \<1min, \$270k/año)
- [ ] Seleccionar región secundaria: mantener en EE.UU. (Norte de Virginia + Oregon/otra región US) vs São Paulo vs evaluar opciones europeas
- [ ] Equipo de negocio y BUs: alinear visión de criticidad de negocio con criticidad técnica para definir perímetro de aplicaciones críticas 24x7
- [ ] Evaluar costos comparativos de regiones europeas vs São Paulo para decisión final de región secundaria
### Próximos Pasos
- [ ] Alcanzar 50% de cobertura en clasificación de aplicaciones para Q3
- [ ] Iniciar onboarding de primeras aplicaciones críticas para multi-región en Q3
- [ ] Revisar y presentar visión AI-first de seguridad en próxima reunión
- [ ] Incluir modelo de Red Team en próxima presentación de InfoSec
- [ ] Equipo de Data y TI: pressure testing de integración de MCPs vía Cloudflare
### Programa de Resiliencia y Continuidad de Negocios
**Contexto Actual**
- Infraestructura en una sola región (Norte de Virginia)
- Más de 900 aplicaciones expuestas
- Más de 250 bases de datos
- Observabilidad no estandarizada entre equipos
- Punto único de falla regional
**Cuatro Iniciativas Principales**
**1. Categorización por Criticidad**
- Modelo de 4 niveles (Tier 0-3) basado en impacto operacional y financiero
- Cobertura actual: 24% de aplicaciones clasificadas
- Meta: 50% para Q3, 100% eventualmente
- Estrategia de adopción orgánica mediante incentivos (más libertad en tiers bajos, más resiliencia/seguridad en tiers altos)
- Coordinación con equipo de GRC y Camila (compliance y riesgos)
**2. Observabilidad Estandarizada**
- Tiempo medio de detección actual: 8h 37min (segundo semestre 2025)
- Meta 2026: reducir a menos de 1 hora
- Aumentar cobertura de monitoreo para detectar problemas antes que los clientes
- Automatizar detección y ruteo de incidentes
- 100% de equipos con contextos clasificados en herramienta de ruteo
- SLOs de disponibilidad definidos para Tier 0 y Tier 1
- Inicio de Guilda de Observabilidad en Q2 para replicación de conocimiento
- Visibilidad ejecutiva de DoraMetrics y postura de resiliencia
**3. Backup y Redundancia**
- Situación actual: backups limitados a 30 días, misma cuenta y región
- No conforme con reguladores
- Nuevo modelo: backups cross-account y cross-region
- RPO y RTO formalizados por nivel de criticidad
- KPI: \>95% de workloads conforme con política de backup
**4. Operación Multi-Región**
- Objetivo: capacidad de operar en dos regiones (inicialmente no simultáneas)
- Foco en Tier 0 y Tier 1 para fase inicial
- Q2: actividades de bootstrap e infraestructura base
- Q3: onboarding de primeras aplicaciones críticas
### Opciones de Estrategia Multi-Región
**Opción B: Solo Backup (Activo-Pasivo)**
- RTO: hasta 4 horas
- RPO: más de 24 horas
- Costo: \~\$200,000/año
- Backup fuera de cuenta y en otra región
**Opción C: Pilot Light (Recomendada)**
- Infraestructura provisionada en dos regiones simultáneamente
- Para Tier 0 y Tier 1: estrategia activo-activo con shift manual
- Para Tier 2 y Tier 3: recuperación manual vía backup
- RTO Tier 0/1: \<1 minuto
- RPO Tier 0/1: prácticamente 0 segundos (replicación)
- Costo: \~\$270,000/año (\~\$120k/mes adicional vs Opción B)
### Consideraciones de Negocio Discutidas
**Criticidad por Línea de Negocio**
- Operación de crédito: menor impacto en paradas cortas (3-4 horas tolerables con impacto)
- Operación de cartón: más crítica, depende de terceros como Pomelo
- Funcionalidades core de muchos productos no disponibles 16h/día actualmente
- Evolución futura hacia operación de ventas y cobranzas cada vez más agéntica 24x7
**Sugerencia de Enfoque**
- Comenzar con perímetro pequeño en modelo activo-activo
- Aprender cómo operar ese modelo
- Definir aplicaciones basándose en criticidad técnica + criticidad de negocio para continuidad 24x7
- Expandir conforme la compañía evolucione
### Selección de Región Secundaria
**Opciones Consideradas**
**Norte de Virginia + Otra Región US (Oregon u otra)**
- Mitiga riesgo regional parcialmente
- Mismo país, posibles riesgos geopolíticos
- Costo similar a región primaria
**São Paulo (Recomendada inicialmente)**
- Diferentes países
- Más cercana a clientes
- Donde ya se transfieren datos
- Costo más alto (infraestructura Brasil más cara)
- Ya contabilizado en estimación de \$270k
**Discusión sobre Viabilidad**
- Riesgo de caída simultánea de múltiples regiones US: extremadamente remoto
- Pregunta: ¿Por qué São Paulo y no Argentina, Uruguay, Chile o España?
- Limitación: AWS solo tiene datacenters en América en EE.UU. y São Paulo
- Europa: tiene datacenters, costo a evaluar (no sería 2x como Brasil)
- Decisión: evaluar costos de opciones europeas
### Programa de Madurez InfoSec
**Progreso General**
- Evolución: de 23% a 28% de madurez
- Métrica: de 1.3% a 1.66%
- Cumpliendo objetivos esperados del período
### Principales Entregas InfoSec
**CIRA (Acreditas Intelligence Response Automation)**
- Solución para triaje y respuesta autónoma a eventos de seguridad
- Integración Cloud Code con SIEM (centralizador de logs)
- Análisis y correlación automática de todos los sistemas
- Descarte automático de falsos positivos
- Operación 24x7 sin intervención manual
- Reduce necesidad de headcounts para investigación manual
- Trazabilidad completa para auditoría
**Módulo de Inventario y Monitoreo Unificado**
- Centraliza información de herramientas de seguridad (perímetro, endpoint, antivirus, equipamiento)
- Cobertura: de 20% a 87% del parque de equipos
- Monitoreo en tiempo real de equipamientos (Mac y Windows)
- Seguridad de red y actualizaciones automáticas de seguridad
**Herramienta de Seguridad Cloud (Crawler)**
- Open source para análisis de conformidad en Cloud
- Visibilidad de controles de seguridad y clasificación de madurez
- Sugerencias automáticas de corrección
- Próximo paso: remediación automática por agentes (no solo recomendaciones)
**Herramienta de Análisis de Impacto de Negocios (BIA)**
- Desarrollada por GRC
- Consume documentos de Confluence para análisis automático
- Reduce tiempo de análisis de semanas a 1-2 semanas
- Requiere base de conocimiento unificada y actualizada para confiar en información
**Stack de Seguridad para AI**
Modelo de 4 capas de protección:
1. **Capa de Protección**
	- Validación en tiempo real de acciones de agentes
	- Filtros para impedir comandos peligrosos (ej: exclusión de bases de datos)
	- Protección de ambientes críticos
2. **Capa de Visibilidad**
	- Uso completo de funcionalidades Cloudflare ya contratadas
	- Mayor seguridad de perímetro externo sin costo adicional
3. **MCP Gateway vía Cloudflare**
	- Gateway centralizado para todos los MCPs
	- Visibilidad y trazabilidad completa de conexiones de agentes
	- Inventario actualizado de qué agente conecta dónde
	- Capacidad de tomar acciones preventivas
	- Configuración transparente para usuarios (no requiere instalaciones manuales)
	- Primer caso de uso: MCP de Redshift
4. **Capa de Auditoría**
	- Mapa completo de acciones de AI
	- Observabilidad de modelos, datos e infraestructura
	- Identificación de no conformidades
5. **Capa de Autorización**
	- Gestión centralizada y automatizada de identidad
	- Control de acceso por tripulante a agentes específicos
	- Trazabilidad completa
### Temas para Próximas Reuniones
**Visión AI-First de Seguridad**
- Falta definir visión agéntica clara (vs early detection/dashboards tradicionales)
- Objetivo: agentes que hacen monitoreo, no personas monitoreando dashboards
- Revisitar conversaciones de febrero/marzo sobre transición de proveedores
- Proveedores tradicionales vs proveedores AI-native
- Ciclo de monitorear → actuar debe ser agéntico
**Red Team**
- No hay equipo específico actualmente, pero está contemplado en nuevo modelo
- Creando pseudo-red team agéntico de bajo nivel
- Corto plazo: puede necesitar red team tradicional para concatenación compleja de vulnerabilidades
- Futuro: red team también agéntico

## Transcrição

que hicimos para las aplicaciones, es un trabajo que va directamente a apoyar al equipo de operaciones cuando hablo de tratativa de incidentes, entender el SLA, entonces todo el trabajo allí. y junto a operaciones también. Hola, ¿todo bien? ¿Analu no va a entrar? ¿Entonces podemos comenzar? Podemos. Muy bien. Tenía que dar una parada.
Estuve aquí cinco horas sin parar. Está bien, está bien. Bueno, entonces aquí el objetivo es hablar hoy de un programa que desde el inicio de este año no pudimos traer aquí. Tuvimos que enfocar más en el aumento de la maturidad de InfoSec, fueron algunas conversas.
Entonces hoy estamos traciendo aquí el programa de residencia. de aumento de maturidad y de resiliencia. Vamos a hablar un poco del escenario actual, muy brevemente, traer un poco aquí del programa, de la estructura del programa, y de la evolución también, ¿está bien?
Así que, para hacer una introducción muy breve, creo que hoy, dentro del escenario que tenemos en Acreditas, mirando para toda nuestra infraestructura, hoy tenemos infraestructura en solo una región. Si tenemos algún tipo de problema, impactamos todo. Hoy tenemos más de 900 aplicaciones que acaban siendo expuestas. Si generamos un incidente más generalizado, afectamos todo. Así que, hoy, estamos haciendo un programa enfocado en…
redundancia real, conseguir dar visibilidad de cómo está hoy la categorización de las aplicaciones, qué efectivamente es crítico, qué tiene más impacto, si tengo un problema, ¿qué es lo que tengo que subir primero? Tener un plan de continuidad de negocios, algo materializado aquí junto con las ingenierías, y nosotros trabajar sobre automación y uso de IA dentro de todo este proceso.
Entonces, aquí el objetivo es conseguir reducir, disminuir este riesgo, mitigar este riesgo, y también conseguir tener un tiempo allí, en caso de que haya algún problema, de recuperación rápida. y, principalmente, soportar aquí crecimiento en escala, que es lo que queremos, ¿no? Crecer. Entonces, estamos preparados para este crecimiento aquí. Convidé a Rafa hoy para participar con nosotros. Él es una de las personas que está al frente en el equipo de Foundations del programa también.
Entonces, Rafa, bienvenido aquí a la reunión. Fica tranquilo ahí para poder compartir un poquito, ¿tá?
Hola.
Esencialmente, dentro de este programa, tenemos cuatro iniciativas diferentes, aquí hay un breve resumen sobre ellas, voy a entrar más en detalle sobre ellas. el progreso que hemos tenido en cada uno de estos momentos, pero la primera de ellas es sobre categorizar para que podamos mensurar el impacto y, eventualmente, nuestro...
plano de respuesta a un eventual incidente con base en la criticidad o en la importancia de una aplicación. Esencialmente, identificar aquello que, caso falle, impacte al cliente o a la recepción. Dentro del modelo que adoptamos de categorización, tenemos cuatro niveles que esencialmente van de infraestructura base
servicios que tratan apenas de productividad interna y que, consecuentemente, son una prioridad general. La segunda iniciativa dentro de este programa... Sólo una cosa, Rafa. Esta primera parte la categorizas por criticidades. eso por confirmar. Entiendo que ustedes están coordenando con a Camila en la parte de compliance y riscos integrados, porque él está haciendo un mapeamento de los riscos en tu endacreditas.
incluyendo riscos de operación AES, incluyendo esta parte de riscos tecnológicos. Esto es un input importante para hacer eso. Entiendo que eso está coordenado. Sí, sí, y hay un trabajo aquí totalmente en conjunto con las ingenierías, inclusive para que podamos hacer esta categorización.
Y con el equipo de GRC, que hoy es quien hace la punta conmigo, exacto. Y volviendo, el segundo aspecto es sobre observabilidad. Necesitamos saber cuándo algo falla, lo antes posible, de preferencia, antes de nuestro cliente, de nuestra tripulación. Y aquí nuestro foco está en padronizar nuestras capacidades de observabilidad. Tenemos equipos que observan muy bien sus contextos, sus aplicaciones, y equipos que no observan tan bien aún.
que queremos homogeneizar estas capacidades y con base en esta homogeneización, conseguir identificar fallas de forma automática. También voy a entrar más en detalles en el próximo slide. El tercero pilar es sobre redundancia de backup. Hoy, como Afa explicó, esencialmente nuestros backups residen en el lugar en que el workload reside. Entonces, si tuvimos un nuevo incidente en AWS,
que tiran una región del aire o si tenemos un incidente de seguridad que, eventualmente, comprometa una de nuestras cuentas de AWS si nuestros backups están esencialmente comprometidos también. Y, por fin, focando en este aspecto de... de región y de disponibilidad geográfica, la última iniciativa dentro del programa de resiliencia trata sobre la capacidad de conseguir operar en regiones diferentes en un primer momento, no simultáneamente, sino mirando
como objetivo para tener esa capacidad para un subset de workloads, para aquello que está en Tier 0 y Tier 1. Puedes pasar, Fabio. Bueno, hablando de nuestro escenario actual y de la transformación que vamos a necesitar promover, tenemos esencialmente más de 900 aplicaciones, más de 250 bancos de datos, como comenté, un escenario de observabilidad no padronizado, entonces, equipos que están haciendo muy bien y equipos que necesitan ayuda en ese sentido.
Y, bueno, como rotamos en solo una región, un punto único de falla. Y para Acredita de mañana, nuestro objetivo aquí es tener dos regiones, esencialmente para reducir riesgo y aumentar nuestra cobertura de observabilidad de forma padronizada, tanto para las nuevas 900 aplicaciones en ambas regiones, como para todos los bancos de datos.
Puedes pasar foco.
Y aquí otro recorte, más desde el punto de vista de la tecnología, quebrando en cuáles camadas componen operar en múltiples regiones y cuáles disciplinas, esencialmente... Estamos hablando de observabilidad, pero también de engañar al equipo de operaciones. Este es un programa, una iniciativa que indirectamente toca en nuestro pilar de KTLA.
ya mirando para la capacidad de sobrecargar menos el equipo de operaciones y conseguir responder a incidentes dado que nuestra observabilidad se torna padronizada a través del uso de A. Y entonces ella puede identificar si tengo un problema, ya tomar una acción sobre eso, ya abrir el incidente allí, y entonces tengo menos interacción con la ingeniería en algunas frentes y tengo menos interacción también con el equipo de operaciones en algunos casos más simples.
Entonces todo esto aquí está muy relacionado. Una pregunta muy básica. Aquí, cuando hablamos de dos reyos, hablamos de Baca. ¿Estamos hablando de que una región es activa y otra región es pasiva o estamos hablando de un modelo activo-activo en que estamos regulando el flujo de operaciones entre los dos?
o qué es lo que estamos hablando. Bueno, yo pretendo entrar en detalle de esto más adelante, pero ya... Ok, continuando, continuando. ¡Bien! ¿Puedes seguir, Fabio, por favor? Y sobre la evolución del programa, focando solo en la iniciativa de categorización. Hoy, esencialmente, tratamos todas nuestras casi 900 aplicaciones de la misma forma. No podemos, en caso de un accidente, saber qué necesita ser restaurado primero.
sin criterios de priorización. Y lo que tenemos hoy, ya con la iniciativa concluida, son dos dimensiones de clasificación. La primera, enfocando el impacto operacional, de 0 a 3, y la segunda focando en el impacto financiero, en el impacto en el producto. Entonces, si una aplicación está en un contexto que es de alto impacto financiero, o en un contexto de bajo impacto financiero.
Podemos seguir? Tenemos una dinámica de fallback por padrón. Si el equipo no clasifica, consideramos que la aplicación para fines prácticos es de T3, con menor impacto entre todos y bajo impacto financiero. En este momento, nuestra cobertura de clasificación por parte de los equipos de ingeniería está en aproximadamente el 24%. Nuestro objetivo es alcanzar al menos el 50% de clasificación.
Y aquí necesitamos un apoyo de los equipos de ingeniería, pero esencialmente fuimos por el camino de no obligar a los equipos a clasificar las aplicaciones en un primer momento. Porque entendemos que, dado el impacto, como veremos en la siguiente tabla, que esto tiene un costo, eventualmente, poner una aplicación en un tier más crítico de lo que realmente es,
Nos gustaría que los equipos hicieran esto de manera pensada y, por lo tanto, estamos expandiendo las capacidades de nuestra infraestructura en torno al modelo de clasificación. Entonces, eventualmente, un equipo puede tener más libertad estando en un tier más bajo, que genera un incentivo.
Pero al mismo tiempo tiene más libertad y menos opción de elegir si va a funcionar en instancias de spot o no, que es esencialmente un tipo de... de capacidad efémera que no combina con workloads que son críticos y, al mismo tiempo, el tiempo tiene más resiliencia, más seguridad si está en un tier más alto, consecuentemente un costo mayor.
Estamos incentivando la adopción orgánica a través de la adición de efectos colaterales con base en la clasificación. Y en este momento hemos alcanzado el 24%, la idea que vamos acompañando a lo largo del año. la evolución de este número. En la práctica aquí creamos un modelo donde definimos los tiers, de lo que es menos crítico, más crítico, y la ingeniería hace el trabajo de ver si estas aplicaciones son referentes a este tier aquí. Y lo que queríamos es que este trabajo fuera intencionalmente ya muy bien hecho,
para que podamos clasificar de la manera más correcta posible. ¿O un 50%? No, tenemos un objetivo de 100%, inclusive toda la parte de clasificación, de categorización que creamos. Só que agora, talvez tenha faltado colocar aqui, né, Rafa, que era para Q3 a gente conseguir chegar aqui en 50%, tá? Acho que faltou só colocar aqui Q3, tá bom?
Esencialmente, lo que queremos evitar aquí es un copia y cola y todas las aplicaciones se vuelven tier 3, por ejemplo, porque necesito clasificar, porque este es un ejercicio que genera impacto en N dimensiones, así que queremos que los equipos de hecho piensen sobre la clasificación más adecuada.
Rafa, en D.E.A. hicimos una operación, que en realidad fue una operación de una persona en una tarde, en algunas horas, con Yaa, obvio. para crear un catálogo de todo lo que teníamos en la camara de delivery, hacer algunas clasificaciones y así, eso ayudó a acelerar mucho. Y dio insights muy interesantes allí. No es una versión final súper refinada, pero después para que podamos llegar a una versión más...
fue un proceso un poco más simple. Así que creo que es valoroso que ustedes evalúen cómo podrían utilizar también este flujo para tomar contexto, ir a fines, enriquecer este tipo de documentación. Fue un experimento muy interesante para nosotros, ¿ok? Muy bien. Bueno, hablando de la segunda iniciativa, de cuatro iniciativas dentro del programa, sobre observabilidad, hoy es nuestro tiempo medio.
de detección de fallas en producción fue en el segundo semestre de 2025, de 8 horas y 37 minutos. Es bastante. Nuestro objetivo para 2026 es reducir este número para menos de una hora de tiempo medio de detección. ¿Y cómo estamos haciendo esto dentro de esta iniciativa? El primer pilar es aumentar la cobertura de monitoreamiento.
Conseguimos detectar lo que hacen nuestros clientes antes a través de, en conjunto con los equipos, crear monitores de... Describen si la aplicación está funcionando y si está atingiendo el objetivo o el contexto de su negocio. Y el segundo pilar, una vez que yo pueda afirmar si la aplicación está atingiendo ese contexto de su negocio,
está siendo también atingido con suceso, automatizar la detección y el roteamiento de incidentes. Para eso, hay una dinámica que ya está funcionando, la construimos en conjunto con un equipo de operaciones también con impacto en detección de KTLO, que crea incidentes automáticamente para que no tengamos que esperar.
el reporte por parte de nuestros consultores o de nuestros circulantes. Pueden seguir, Fabio, por favor. Bueno, y haciendo un drilldown en esta iniciativa en específico, hay tres entregas que ya fueron realizadas por el equipo ahora en Q2, la primera es que 100% de los equipos de ingeniería ya están con...
con sus contextos adecuadamente clasificados dentro de la herramienta de roteamiento de incidentes. Y luego, la segunda entrega, que también se concluyó dentro de este contexto, que ya tenemos la capacidad de rotear los incidentes de manera automática y dinámica. Inclusive, ya tenemos algunos equipos utilizando. Y ya tuvimos la definición de SLOs de disponibilidad para aplicaciones que son tier 0 y tier 1.
cosas que estamos trabajando en este momento para que podamos no solo mirar para la disponibilidad de nuestras aplicaciones, sino para lo que comenté, que es si están alcanzando su objetivo dentro de la jornada de negocio, dentro del contexto de negocio.
Estamos iniciando ahora en Q2 una guilda de observabilidad con el objetivo de involucrar a los equipos de ingeniería para hacer replicación de conocimiento, porque no podemos escalar. en personas, y identificamos una limitación en los experimentos de IA que hicimos hasta el momento, que es...
para conseguir aferrar lo que debería estar mediendo en el contexto de negocio de aquella aplicación, en el contexto objetivo de ella, necesito tener algún dominio, algún contexto en relación a lo que ella hace. Como tenemos cerca de 900... aplicaciones en este momento, la estrategia de la guilda es promover conocimiento para los miembros de los equipos que mantienen estas aplicaciones, para que así, en conjunto...
para que podamos usar el IA y acelerar este proceso de observabilidad también en el contexto de la jornada de negocio. Y ahí, el objetivo final con... con los monitores, tanto de disponibilidad como de alcance de finalidad de las aplicaciones que tenemos, es conseguir ofrecer una visibilidad ejecutiva en relación a cómo...
como están esencialmente nuestras DoraMetrics, pero también nuestra postura de resiliencia, nuestra postura de disponibilidad. Creo que aquí es el punto que comentamos, creo que en la primera o segunda reunión, sobre que no tenemos esta base de conocimiento, documentación, una serie de informaciones que pudiéramos ya consumir.
Así que, con eso, no podemos ser tan efectivos en el uso de aire. Pero, por ahora, ya vamos a iniciar aquí la guilda para poder direccionar, hacer que los equipos de ingeniería… Aprendan más sobre esto y sean multiplicadores.
Sobre estrategias de backup, en el escenario anterior, tenemos backups limitados a 30 días dentro de la misma cuenta, dentro de la misma región, sin protección en caso de pérdida de una región de un ataque cibernético. está en no conformidad con nuestros órganos reguladores. Y lo que estamos definiendo aquí, volviendo a la pregunta inicial,
de Ricardo, es sobre, formalizando el RPO y el RTO con base en el nivel de criticidad, que es un efecto colateral para la clasificación, la realización de backups, tanto cross-account, o sea, en una cuenta fuera de donde el workload está, para aumentar mi postura.
de seguridad en caso de un ataque cibernético, como en otras regiones para protegerse en caso de fallas de infraestructura. Y nuestro KPI para esta iniciativa... está conforme con la política de backup definida para más de 95 de nuestros workloads. ¿Puede seguir, Fabio?
decisión importante, que es entender cuál es el tarjeto de referencia. Está bien. Como no habíamos hablado sobre el programa, queríamos detallar un poco más, pero puede dejar que seremos más objetivos aquí, ¿está bien, Sérgio? Claro. Creo que es la primera decisión que necesitamos tomar, en el caso de que necesitamos definir cuánto agresivo queremos ser en relación a la resiliencia.
el impacto en el coste, podemos mantener el estatus quo, que definitivamente no es la idea aquí. Por eso, en este momento tenemos dos alternativas de incremento desde el punto de vista de la resiliencia. El primero de ellos, como comentó Ricardo Opero,
operar solo con backup, o sea, hacemos backup fuera de cuenta y backup en otra región. Si eventualmente algo ocurre, yo tengo un RTO de aproximadamente hasta cuatro horas. en un RPO de más de 24 horas para reestablecer el ambiente, y esto costaría aproximadamente más de 200.000 dólares por año.
en nuestro escenario actual. O la opción C, que es lo que estamos recomendando en este momento, que es para, además de la estrategia de decap, para tiers que son más críticos, en el caso de aplicaciones que están en el tier 0, infraestructura base, aplicaciones que están en el tier 1, plataformas que impactan múltiples productos, múltiples BUs.
a seguir con una estrategia de pilot light, o sea, tengo mi infraestructura provisionada en dos regiones simultáneamente y si algo sucede, hago un shift manual. de una región para otra, y para los demás servicios, o sea, el tier 2 y el tier 3, vamos recuperándolos manualmente. Y el incremento de costo aquí sería de aproximadamente 270 mil dólares por año.
Para el tier 0 y el tier 1, conseguimos atingir prácticamente 0 segundo de pérdida de datos en la estrategia de replicación y menos de un minuto de tiempo de recuperación considerando el tiempo de cambiar de una localidad a otra. Entao, tornando de vuelta a mi pregunta previa, lo que vos estás hablando de OXAO-B sería el clásico de activo-pasivo, ¿no? OXAO-B es activo.
o vaca de pasivo, por tanto, hay gente precisa levantar o pasivo como vaca tomando más tiempo con o risco de que realmente sea operacional o no en ese momento, etcétera. se ha usado una estrategia de activo-activo. Ambos entornos están activos todo el tiempo y tenemos algún criterio para tomar la decisión de qué volumen está corriendo en activo primero y qué volumen está corriendo en activo segundo.
Exactamente, pero parcialmente, solo para los workloads, aquí estamos hablando de usar un activo-activo, solo para los workloads que son críticos, o sea, para tier 1 y tier 2. Sí, para tier 1 y tier 2. Perfecto, perfecto. Mas esencialmente es eso.
Aquí creo que no necesito entrar en detalle, Rafa, no sé si es muy técnico. Creo que hablamos un poco de la clasificación de los FIIRS, ¿no? Exactamente.
Siguiendo con Multiregion, aquí traemos visibilidad de lo que estamos haciendo en Q2 y lo que pretendemos hacer en Q3. En Q2 son esencialmente actividades de bootstrap. Aún no estamos involucrando a los demás equipos de ingeniería para que en Q3 podamos hacer un boarding de las primeras aplicaciones críticas. Hoy en Terzaro solo tenemos infraestructura,
no dejan un tiempo total de autonomía para operar, para que en Q3 comencemos de hecho a engajar con los equipos en la estrategia de replicación entre regiones. Podemos seguir. Recordando aquí que tenemos la toma de decisión, este es el punto en el que estamos ahora. La primera toma de decisión era en relación a la estrategia,
Activo, Activo o Sobe, Cato. Aquí estoy entendiendo que seguimos con Activo, Activo. ¿Cierto Ricardo?
Bueno, podemos ver de nuevos los costos. Exactamente, por eso estaba hablando, que estamos dedicando mucho tiempo a construir, construir, construir, mas ya llegó el punto de aplicaciones y demás. La gente la vida entera pasó con el modelo de izquierda.
hasta hoy, sobrevivimos hasta hoy. La pregunta es, queremos mantenernos como hasta hoy o queremos ir a lo que sería algo parecido a no ser a best practice o lo que sea, vamos a gastar 120 mil dólares a más. por mes, creo que esa es la decisión. Y las implicaciones que no estoy acabando de entender. ¿Qué sucede? Si tenemos un banco digital que opera todos los días en el bolso del cliente, cualquier parada en la operación es una catástrofe.
Cuando no es un banco de día a día, en general, el impacto que eso trae a la operación es obviamente mucho menor. Por eso, siempre que tuvimos alguna incidencia, es un saco porque uno necesita pausar las campañas de marketing, de toda una serie de cosas, pero la gente no mueve, no tiene un gran desafío.
Esa sensibilidad, ya que esto me lo que... necesitando de vosotros para que ayuden a tomar esa decisión, porque claro, es obvio, me gustaría más que en un evento que tiene una probabilidad de 0,1% de acontecer estar cubierto. vale eso un millón de reales al año, sí o no, es difícil de avaliar por aquí.
para la operación de crédito es ok, pero tenemos la operación de cartón, esta operación en sí es la más crítica. Entonces podemos pedir para la operación de cartón que decidan si quieren pagar esto, por eso estoy separando, crédito es una operación de crédito.
Tenemos una operación de cartón donde tenemos una serie de cosas relacionadas con terceros. Por ejemplo, ¿será que da para tener una operación de cartón que roda en una plataforma un tercero si necesario? ¿O cuál es la parte de la operación de cartón que ficaría trabada?
Yo entiendo que si caemos en nuestra plataforma, pero no caemos en órbitas, ¿Se mantiene o no se mantiene? ¿Cuáles son esas relaciones? Siempre mantengo. No, porque estoy en multipaís, no consigo nada en ese estado. Bueno, sí. No, no, es un buen punto, concuerdo, serio. Tal veo que precisamos incorporar, partiendo de ese análisis de esos tres escenarios, desde un punto de vista de...
Precisamos incorporar otra variable que es la criticidad para los negocios, productos, etcétera, de tener esa continuidad de 24 por 7. porque efectivamente eso muda, ¿no?
o perímetro. A mí me ha avisado ahora mismo sería que, igual que Bon, que en este contexto de este año que estamos dando un salto de maturidad, de fazendo ese esfuerzo de transformación, tener algún perímetro evoluido a modelo C de activo a activo para comenzar también a aprender cómo hacer eso bien.
ese perímetro puede ser pequeño lo que estamos hablando, entonces la vega conversa es ¿qué aplicativos puede ter sentido mudar a ese modelo? activo a activo, desde el punto de vista de criticidad tecnológica, más también desde el punto de vista de criticidad para un negocio de tener continuidad de 24 por 7, todo tiempo, fin de semana, etcétera.
Podemos comenzar con un perímetro pequeño, que tal vez eso es ofronte, decartado de crédito. Está bueno. Más comenzamos a, como modelo de operación de la compañía, a tener algunos sistemas, algunos aplicativos, algunos productos operando ya de esa forma.
A futuro, conforme la compañía pueda evoluir, tener más productos de ese tipo. etcétera, podemos ir viendo que el sentido ha mudado. Sí, y hace sentido. Por configuración, tengo muchos productos. que las funcionalidades Core no están disponibles 16 horas por día. Eso es así, que cuando el personal no está trabajando.
Muy tarde funcionaría el score, ¿sabes? Entonces, esto es como que intentando buscar el trade-off porque yo lo entiendo, ¿sabes? O sea, disculpa, no estamos intentando... No voy a ser el cara chato que no va a ser convencido de que tiene que tener duplicidad, etc.
No es eso que estoy hablando. Tomeo, que estoy colocando un contexto específico, ¿crees?, donde un cliente que quiere hacer X hoy tiene que esperar 16 horas para ser atendido. Y entonces ahí simpatizo, por otro lado, con la idea de Norvirginia. Imagínate que tengo que explicarle a mi amigo que no, que sucedió un terremoto en Norvirginia y que hasta mañana no lo atenderé.
¿De qué estás hablando? Es muy loco, ¿no? Direccionalmente, cero duvida. Es más como la gente consolida recursos, lo lleva para que investa en las cosas ciertas y va haciendo test hasta llegar a eso. Está entendido, yo tengo... Inclusive... No, solo... Disculpa. No, no. Fale, fale. No, lo que yo iba a decir es que cuando hablamos aquí de, de repente, avaliar Pomelo, ver si ellos tienen allí esta cuestión de disponibilidad, nosotros también tenemos que ver el costo, ¿no?
equilibrar el costo dentro de lo que es el contexto aquí, ¿está bien? Disculpe, pero ¿menos el costo de quién? No, es que yo digo así, ¿no? Tenemos que entender primero qué es lo que hace sentido para el contexto de créditos, y si yo estuviera hablando, por ejemplo, solo de la operación de cartón,
Ah, la empresa, ¿qué ofrece en términos de disponibilidad, etcétera? Vamos a avaliar el costo que tenemos hoy. Yo creo que es solo avaliar los escenarios, lo que quise decir. Y el costo de esos escenarios. Estas empresas ya se han obligado a... Juanpa Palmeiro ya ha obligado a mantener videos para recursos.
Yo creo que el punto principal es si podemos operar si tenemos un problema. Exactamente, el punto es si Apomelo continúa trabajando en las creditas o no, eso simplemente es un problema que se origina en la experiencia del usuario que no puede acceder al aplicativo o es un problema que el cartón no pasa.
dentro de cuando él va al negocio. Son dos problemas diferentes, ¿no? Un, pues estar dado donde está nuestra estrategia actual, hoy, de cartones, puedo vivir 3-4 horas sin eso, pero sería un impacto. ¿Por qué? Porque ahí está desbravando esa área. Por eso, tener un poco de garantía de que está hecho el doble clic sobre cuáles son los impactos reales que nos encontramos, eso que nos ayuda.
Sí, también, al mismo tiempo, en la medida que vamos a evoluir a una operación de vendas y colecciones cada vez más agénticas, cada vez más 24x7, la disponibilidad va a ficar más relevante. Más, siendo bien prácticos, voy a chocar tal vez lo que vosotros podéis hacer como próximo paso. Tengo una conversa con los teams de negocio, con las BUs, para tratar de alinear con ellos esa WISAO. Vosotros traen aquí la WISAO de Criticidad y Técnica.
que algunos aplicativos, inclusive de seguranza, son muy críticos. Y puedes combinar con avisados de criticidad de negocio, de disponibilidad de 24 por 7, con... continuidad alta. Combinando ambas visores podemos definir o podemos ver dos o tres alternativas de algunos aplicativos en un perímetro pequeño para comenzar a...
No, quedó claro, quedó claro. Perfecto. Y entonces, el último punto de decisión que necesitamos de ayuda es, para el contexto de multi-región y también para el contexto de backup, necesitamos elegir cuál es nuestra región secundaria. Hoy operamos en la Virgenia y tenemos la posibilidad de operar en otras regiones dentro de Estados Unidos también, tenemos workloads en Oregon, por ejemplo.
Y eso mitiga el riesgo regional de forma parcial. Parcial porque todavía estamos en el mismo país. Entonces, eventualmente, el contexto geopolítico puede acabar siendo... un peso relevante aquí, y una otra opción que traemos como recomendada es tener como región secundaria
la región donde nosotros también transferimos nuestros datos, la región de São Paulo, que a pesar de ser más caro, esto ya estaba contabilizado en la cuenta que vimos, está fuera de… Estamos hablando de dos países diferentes, ¿verdad? No tenemos workloads en este lugar, el costo es más caro porque el costo de infraestructura en Brasil es más caro.
Pero al mismo tiempo estamos en otro país, incluso más cercano a nuestro cliente. Los remotos problemas que hay en TTV en los últimos 15-20 años fue la caída de una rilla en Estados Unidos. Nunca en la historia, varios reyes de Estados Unidos cayeron simultáneamente. Si eso no sucede, es una crisis mundial.
Es americana también, así que no sé si justifica el costo extra de mantener una estructura en S.P.A.U. El problema es la disponibilidad. De nuevo, es una cuestión de cuál es el tamaño del riesgo. Yo creo que el riesgo para cambiar al SAO-2 Es un riesgo muy, muy, muy remoto, ¿no? Está bien. Bueno, entonces... Incluso la pregunta sería... Incluso la pregunta sería... Si quieres migrar a otra región para...
Hay que evitar el riesgo de Trump, porque Sao Paulo y no Argentina, Uruguay, Chile o España, aquí somos monseños, normalmente no tenemos un político casi extraño. A ver, tipo, no sé por qué Sao Paulo tenía que ser la hembra que la gente tiene operación en México, que la gente es una empresa global, no me casaría con ese tema de Sao Paulo, pagar justo Brasil.
por el hecho de tener Sao Paulo sobre la mía de la costa. No por el cuento, no mundo como el mundo de hoy, ¿está? Eso la gente, fico con el derecho de revisitar en función de cómo evolvía el mundo. Perfecto. Reagiendo rápido, ¿por qué no otros países en América del Sur? Porque no tenemos un centro de datos de Amazon. En América tenemos Estados Unidos y São Paulo.
¿Y en Europa? En Europa tenemos datacenters en Europa. ¿No tendría el 2x de costo Brasil? ¿Sería un x o sería diferente? Tiene que avaliar. Tiene que avaliar. No es 2x igual a Brasil. Brasil es la región más cara. Brasil y Asia, en realidad. De repente sí, para este tipo de cuestiones.
Estoy con Ricardo, o sea, ¿el potencial de los Estados Unidos para entrar en un colapso por algún motivo y tal? Baja. Bueno, es muy, muy, muy baja. Pero si quieren colocar una segunda región que sea un costo parecido a la primera región de los Estados Unidos o era algún país europeo que tenga y de repente, pues...
¿Consigues, Teresa, eso que estás buscando de ese estándar de aviación que es, no? Cumplimos exactamente el horario. Deu 2 minutos de sobra. Ahora yo voy a hablar de Infosec brevemente, ¿está bien? Perfecto. Voy a tomar un poco de agua. Voy a ir hablando, ¿ok? Aquí vamos a traer la evolución del programa y algunas principales de las entregas que hicimos en el último mes.
Con relación al aumento de maturidad, el mes pasado estábamos en 23%, salimos de 1,3% a 1,6%, y ahora estamos en 28%, estamos en 1,66%. Dentro de lo que es esperado, en términos de evolución, estamos cumpliendo todo lo que necesitamos en estos períodos.
Aquí no voy a entrar en detalles, pero aquí hay una lista macro de varias frentes de trabajo, varios servicios, herramientas que entregamos. en los cuatro pilares que tenemos aquí. Quien tiene cualquier duda, nos llama aquí en Asíncrono. Y aquí también hay los próximos pasos. Hablando de las principales entregas. Pasa, ¿puede retornar? Sólo un segundo, por dar una viada rápida.
aunque está en negrito, ¿no? Aquí, yo voy a hablar un poquito de esos que están en negrito, aquí enfrente, que están relacionados con las principales entregas. Entonces, voy a traer aquí, voy a traer aquí en frente. Entonces, hablando aquí de las principales entregas, yo creo que la primera aquí...
es el CIRA, lo llamamos CIRA, Acreditas Intelligence Response Automation. En realidad es lo siguiente, es una solución para triaje y respuesta autónoma a eventos de seguridad. Entonces, el equipo de Defensive Security integró el Cloud Code con el CIEM, que es el centralizador de logs de seguridad, que mira todas las herramientas que tenemos en Acreditas,
y centraliza estos logs. Creo que el gran punto de esta herramienta es que hace una análisis y correlación automática de todos los sistemas. Pero, hoy, la triaje de esto se hace manualmente. Entonces, a veces la persona tiene inúmeros logs allí y tiene que evaluar uno a uno, ¿no? Y a veces, ¿qué sucede? Demora mucho para identificar un problema, tenemos alertas que nunca se investigan, ¿no? Y acaba demandando mucho tiempo para esta triaje manual.
Entonces, ahora, con esta solución, vamos a hacer una criación automática. Entonces, él va a hacer esta barradura de los logs aquí, va a correlacionar y ella ya va a descartar falsos positivos. También estamos categorizando algunos ítems para que él consiga hacer esta correlación y, para algunas frentes, conseguir tomar alguna acción aquí
para direccionar lo que fue identificado, ¿está bien? Aquí hay un punto importante, que acabamos teniendo una operación 24 por 7, porque esto de aquí está rodando 24 por 7, Y aquí hay otro punto, que así, hoy tenemos RedCount, que son personas que están haciendo esta triaje manual. Entonces aquí acabamos teniendo necesidad de menos investigación manual.
Como estamos hablando de tener una análisis inteligente, autónoma, podemos ser escalables e, inclusive, otimizar aquí cuando hablamos de headcounts, ¿sí? Y aquí hay otro punto que podemos rastrear, ¿sí? todo lo que necesitamos en términos de auditoria. Entonces, él varía todos los logs allí, y si tenemos algún punto de auditoría, podemos identificar y usar esa información allí como evidencia también.
¿Está bien? Aquí estamos hablando de otra herramienta que fue desenvolvida internamente por el equipo. Es un módulo de inventario y monitoreo unificado. Entonces, aquí es para centralizar todas las informaciones de las herramientas de seguranza, cuando hablo de perímetro, cuando hablo de endpoint, antivirus, y principalmente equipamiento.
Porque hoy no, ahora ya tenemos, pero no teníamos visibilidad de lo que está sucediendo en los equipamientos de los controladores, ni en Mac, ni en Windows. Entonces, ¿qué hicimos? Conseguimos... y centralizar este inventario aquí. Y conseguimos salir de 20% de la cobertura, de saber lo que estaba sucediendo con algunos equipamientos, para 87% del parque como un todo.
Entonces, ¿qué hacemos en la práctica? Estamos monitoreando, en tiempo real, los equipamientos de los tripulantes y podemos ver todo lo que es seguridad de rede. para todo lo que es Macbook, para equipamientos Windows, y vemos para todo lo que se necesita hacer de actualización de seguridad en los equipamientos, podemos disparar esto de forma automática también.
Aquí empezamos a tener más visibilidad y a trabajar más automación sobre lo que tenemos del parque. Antes no teníamos este trabajo y no teníamos esta visibilidad.
Aquí hablando de Cloud, también no teníamos una visión clara de maturidad y de cómo estábamos en términos de conformidad con Cloud. Aquí hay una herramienta que hicimos una análisis, es una herramienta de Open Source, que es el crawler, y ¿qué en la práctica va a hacer? Va a dar bastante visibilidad aquí, tanto de control de seguridad, entender si nuestro ambiente de Cloud está conforme.
va a clasificar este índice de maturidad aquí y va a dar las sugestiones de corrección. Entonces, estas sugestiones de corrección serán generadas de forma automática. y ahí vamos a trabajar en esta base de conocimiento también para conseguir cada vez más la autonomía para hacer la sugestión de estas correcciones. Aquí estamos en un próximo paso ahora, que es que estos agentes sean autónomos para la remediación automática.
y no solamente para que él haga las recomendaciones. Entonces, aquí podemos tener un panorama de cómo está la salud de lo que estamos hablando hoy de Cloud en términos de seguridad.
Aquí traje en la última montaña esta otra herramienta que fue desarrollada para que podamos tener una visión general de todo lo que tenemos en seguridad hoy, de todos los pilares que tenemos. Ahí, en aquel momento, nos dijimos que íbamos a desarrollar y a evolucionar la parte de GRC en lo que tiene que ver con análisis de impacto de negocios. ¿Entonces, qué hicimos? ¿Qué desarrollamos?
Desenvolvimos, un día, una avaliación de impacto aquí. ¿Cómo era en el modelo tradicional? Una persona tenía que ir allí, tomar una planilla, analizar las dependencias, mapearlas, todo era un trabajo muy humoroso, muy manual y demoraba mucho tiempo. Era un trabajo más de análisis operacional. Con la herramienta, conseguimos hacer esta análisis consumiendo documentos de Confluence.
y conseguimos reducir el tiempo de análisis para una o dos semanas más. Entonces, ustedes van a preguntar, ok, pero Confluence está desactualizado, ¿no? Muchas veces. Entonces, ¿qué vamos a hacer? Aquí entra mucho el punto que hemos hablado sobre tener una base unificada, sobre conseguir consumir información de una base unificada para que no necesitemos hacer
una validación humana, porque en el momento en que consumo de una base allí, puedo tomar y tener a los agentes trabajando, haciendo toda esta validación, y nosotros teniendo confianza en la información, sin duvida de que está desatualizada.
¿Alguna duda? Está bien. Está entendido. Está bien. Aquí hay algo muy legal. Ricardo ya sabe. Tiago también acompañó. Creo que Aurelio no estaba en la presentación. pero pensando en stack de AI, no lo creen, ¿no? Entonces, ¿qué hicimos en la práctica? Hicimos aquí, definimos un modelo de stack para que podamos…
para cubrir todas las camadas de protección para IAI. Entonces, aquí estamos hablando de una camada de protección a la que vamos a validar todas las acciónes que están siendo hechas con agentes, con uso de a... en tiempo real. Entonces, vamos a pensar lo siguiente. Alguien creó un agente que tiene algún comando que es para excluir algún tipo de base de datos. ¿Nosotros podemos tener filtros aquí y impedir que alguien crea un agente que excluya algún tipo de base de datos?
y que este tipo de acción sea tomada. Entonces, vamos a conseguir identificar todos los ambientes que son críticos para evitar que acciones indebidas sean realizadas. La segunda camada es una camada de visibilidad, porque hoy tenemos una herramienta, que es la Cloudflare, es una herramienta muy robusta, y no la usábamos con todas las funcionalidades. Pagábamos y no usábamos todo lo que teníamos. Entonces, muchas de las funcionalidades de entregas que hemos hecho aquí de mayor seguridad de nuestro perímetro externo,
es porque estamos usando estas funcionalidades y cosas que no necesitamos pagar más. Esto es importante. Entonces, simplemente llamamos a un compañero, hicimos una evaluación y comenzamos a usar esto. Aquí hemos creado un Gateway, y este Gateway es para mirar al MCP, Sergio. Yo creo que hace dos semanas, en el BPM, ¿no? Tú preguntaste ahí, y aquí lo voy a explicar en el próximo slide, pero fue un trabajo muy legal que se hizo.
Hablando de auditoria, vamos a tener un mapa completo de todo lo que AI hace. Entonces, ver modelos, datos, infraestructura, y el objetivo aquí es trabajar la observabilidad en una camada de seguranza enfocada en AI, para que podamos identificar... para que podamos entender si estamos conformes, si hay algún punto que salió fuera de la curva, si tenemos que tomar alguna acción. Y una camada de autorización, que creo que es una preocupación muy grande que tenemos, que es una gestión integrada de accesos aquí.
Hablando de AI, ya comentamos más de una vez sobre esto, es un tema superimportante. Entonces, tenemos una gestión centralizada y automatizada de la identidad. Así que, garantizando que solo los tripulantes que tengan acceso para ejecutar determinados agentes aquí, van a conseguir este acceso.
y así podemos tener una rastreabilidad completa. Entonces, estamos hablando de camadas para nos ayudar, primero, a enxergar las cosas que no enxergábamos, que no teníamos visibilidad, de lo que estaba siendo hecho de A, de lo que había de la parte agéntica, creo que TI, con el equipo de Data, hizo un trabajo de tener un inventario, muy mirando…
para lo que tenemos hoy interno, pero aquí, con estas herramientas, vamos a conseguir tener un nivel de rastreabilidad y de actuación mucho más efectivo. Aquí, sólo para dar una visión general, no voy a entrar mucho en detalles, pero así, aquí es lo que está en progreso, en lo que estamos en esos cuatro pilares, lo que es la camada de identidad, quién puede hablar con IA, toda la parte de gestión de acceso.
O MCP Gateway, que voy a hablar en la secuencia aquí, que es por donde IA habla, con quién está interagiendo. La parte de postura, si tenemos algún punto que no está bien configurado o está vulnerável. E a parte do runtime protection ali que eu comentei, que é a gente conseguir em tempo real identificar o que está sendo feito e conseguir tomar uma ação para evitar um problema.
Y aquí, Sergio, mira qué hermosa cosa este dibujo. Me emocioné, ya le dije a Ricardo. Mira qué hermosa cosa. ¿Por qué? Porque aquí estamos hablando de que... estamos usando la herramienta que ya teníamos, una herramienta de seguranza robusta, para ser un gateway de los MCPs. ¿Cómo es hoy? Voy allí, uso una herramienta externa,
Y yo simplemente conecto aquí, o en Confluence, o en Google, o en Slack, en fin, directo. Entonces, hoy, no puedo ver, no puedo tener rastreabilidad, no puedo tener visibilidad de lo que está sucediendo aquí. ¿Qué hicimos? Desenvolvimos un gating con la herramienta de seguridad, donde aquí podemos ver todo, la visibilidad de todos los agentes, de qué está conectando dónde, de qué está sucediendo, tener un inventario claro. Entonces, aquí tenemos un mapa.
Super actualizado y a gente consigue también tomar acción. ¿Está? Entonces, así... Perdón. Habla un poco mejor cómo funciona esto. Esto no es que Cloudflare sea un MCP, sino que los MCPs necesariamente tienen que estar integrados dentro de Cloudflare, si no, no pueden ser...
¿No pueden ser desplegados? ¿Cómo funciona esto? va a pasar, va a tener un MCP aquí conectando con la Cloudflare, ¿vale? Esto va a ser transparente, transparente. Pero imagina que alguien diga, no, no, yo no... Tipo, estoy en Cloud, boto conectors, Slack. ¿Cómo haces para que eso pase por Clouder?
¿Quieres hablar, Ti?
¿Puedo complementar, si quieres? Pero si quieres responder. No, lo que yo iba a decir, Sergio, es que dentro de Cloudflare, configuramos esto para no permitir que pueda ir un MCP conectado directo, ¿entendió? Podemos configurar en esta camada aquí para que no permita que yo pueda hacer esta conexión directa. Me pregunto cómo funciona eso, porque yo entro en Cloud, tengo que botar los conectores... Ah, sí, perfecto.
Disculpa, no te había entendido. Cuando entres allí, tendrás como si fueras el perfil de allí. Por ejemplo, Sergio podrá conectar a cualquier tipo de MCP, pero ya tendrás pré-configurado allí. los MCPs que usted puede usar. Entonces, cuando usted entra en el Cloud, en vez de usted, ítem a ítem, diciendo, oh, es Slack, es Google, es Gira, usted va a ser transparente. Usted no va a necesitar hacer eso, ¿entendió?
¿Puedo traer un ejemplo aquí para tangibilizar? Tal vez un poco. Sergio, el primer caso de uso que vamos a testar va a ser con... el MCP del Redshift, ¿sí? Tenemos el MCP del Redshift, que es responsabilidad y está en el papel de Data Platform, entonces existe el cluster MCP, existe esta infraestructura aquí.
Aquí tenemos a Claudio en la otra punta. Hoy, para conectar estas dos cosas, por ejemplo, de Redshift, tienes que hacer algunas instalaciones de algunos programas y rodar un script, que no es nativo. Cloudflare, por ejemplo, va a hacer este medio de campo, inclusive va a colocar una camada de seguranza, que hoy es un riesgo, cuando abrimos el...
el Redshift para el Cloud y agente colocó más una superficie, ¿no? de ataque allí y Cloudflare va a ayudar, inclusive va a monitorear esto, tiene varias ventajas de hacer esto vía Cloudflare. Entonces, cuando usted acceda ahora, en lugar de tener que ir allí y liberar para usted, Sergio, este script, crear todo el acceso, usted tiene que rodar esto localmente en su máquina.
Esto ya va a estar configurado por padrón dentro de su clóset, no va a necesitar hacer nada. De Slack va a ser muy parecido, de Slack o de las conexiones padrón. Entonces, a partir del momento en que la persona entra y está en ese grupo de usuarios, por ejemplo, somos parte de una organización dentro del club. Entonces, yo soy parte de la organización de datos.
Allí, todos los MCPs que son relevantes para los datos estarán conectados por padrón. No necesitaremos hacer nada. Ahora, una duda que tengo aquí, pero creo que no hemos explorado esto, es cuándo necesito conectar a un nuevo. Este es un punto que tal vez tendremos que explorar un poco aquí, pero esta conexión va a ser muy fácil.
algo que se colocaba encima de la integración. Y aquí voy a estar hablando, no, no, que usted va a ir para Cloudflare y Cloudflare va a hacer ahí la integración. Pero pasan ahí el pressure testing para garantir que las cosas que hay. A nosotros todo el tiempo, Ricardo, para mí, ¿ficó aquí una sensación?
¿Cómo podríamos definir una visión agéntica de seguridad de información? Que no me parece que esto fue lo que estábamos viendo. Estábamos viendo cosas que están muy asociadas a early detection, monitoreamiento, dashboards. Y aquí, lo que estamos intentando buscar es evitar que coloquen personas para hacer monitoreo. La gente quiere colocar personas.
para construir agentes que hacen el monitoreamiento. Esa visión AI-first me parece que me está faltando aquí. No sé si de repente vosotros podríais tener una conversa. Ricardo, con Fah y con Xime para ver cuál sería su visión del futuro. Sí, lo que hablamos en conversaciones anteriores creo que vamos a volver a revisar. Un poco las conversaciones que tuvimos en febrero.
fue la mudanza mayor del programa, que al final del día, para mí, la mudanza principal es los fornecedores con los que la gente está trabajando, porque el mundo de Infosec es un mundo de fornecedores. un mundo de especialistas en diferentes servicios de seguranza que cualquier compañía del mundo depende de él. Para mí el tema más crítico es que los fornecedores sean ella y FERS, de verdad, lo que acontece siempre, que sea un fornecedor antiguo, maduro, robusto, etcétera.
que pretende ser AI first, mas aún no es, simplemente está incorporando alguna capacidad de nova y ya está. En otro lado, los nuevos fornecedores, que son truly AI native, mas no tan histórico, puede tener dudas a maturidades, etc. Entonces, eso es un poco el transito que hicimos en febrero o marzo, pero tenemos que revisar un poco eso también.
¿Vale? ¿Sabes? Anteriormente en la historia, al final hay un mundo de fornecedores. Ahora debe haber fornecedores que monitoren y debe haber fornecedores que actúan, ¿no? Porque monitorear sin más normalmente no funciona para nada. Monitora y actúa, ¿no?
Entonces, ese monitorear, actuar, crea un lupi, y entonces eso es un lupi que debería ser agéntico, no debería ser un humano al lado mío, diciendo, ahora lo haces, ahora no lo haces. Eso no lo podéis visualizar aquí en vosotros, en lo que os estáis colocando, entonces de repente eso es lo que tiene el poder.
Y nosotros seamos hoy, es cierto, porque nosotros seamos hoy, tal vez la próxima Monday podemos focar en eso, vamos a revisitar de nuevo un poco ese concepto. de cómo de adiéntica va a ser, así va a ser una sala de crédito. Y para mí todo ok, si no paso nada hoy, pero al menos estoy visualizando para entender lo que estamos teniendo que construir. Y hay otra, estaba hablando hoy en la conversa con Andy, Ricardo, después te faló.
Y me trajeron un tema de ciber, dos red teams. Y eso es algo que la gente nos habla aquí dentro. No sé si nos falamos y no temos o nos falamos más y que temos. ¿Alguna cosa ahí?
La conversa fue por ahí, ya que la gente no tiene, cuando la gente cría. Ahora, tiene aquí la historia de un día por año que intenté derrubar cosas, que intenté hacer bestias. para ver si él consigue hacer eso, ¿no? Y eso, en modo escalable, a gente es mía que está haciendo eso todo el tiempo. Sí, un poco, sí.
Súper rápido, ¿sí? Creo que, Sergio, no lo trajimos, pero estamos totalmente con el direccionamiento basado en nosotros y AI. No es que solo tengamos monitoreo, no tengamos acción, no hay eso. Entonces, estamos alineados, lo traeremos en la próxima. Esta cuestión que Ricardo habló del Red Team,
Estamos contemplando dentro del nuevo modelo y hoy estamos teniendo algunas actuaciones, pero no tenemos un equipo específico para ello, ¿está bien? Eso, eso. Sí, son comentarios que hizo Thiago. Va, va. No, muy rápido. Va, va, va. Ah, ok. Ah, no, Ricardo. Aché que se estaba jalando para yo hacer el comentario, va.
No, era por cerrar el tema de Red Team. He dicho que estamos creando ese nuevo modelo de seguranza.
que es como un pseudo-red team, que es idéntico, pero de bajo nivel. Porque el red team es más sofisticado en concatenar vulnerabilidades para encontrar el camino, que puede tomar mucho tiempo. Entonces, ahora mismo, yo creo que no tenemos una visión.
esa concatenación compleja de allientes para encontrar esos caminos. Por tanto, puede ser que en los próximos meses precisemos tener cierto tipo de red team haciendo eso. Eventualmente, en el próximo año, en algún momento, vamos a tener red team también alléntico.
Pero yo creo que en el corto plazo va a ser difícil. Fechou turma, um abraço, tchau, tchau. Brigadão.
